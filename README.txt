GENERATOR PROMPT LKPD SMP - PAKET GITHUB PAGES

Isi paket:
- index.template.html : sumber halaman (berisi penanda alamat situs untuk pratinjau WhatsApp)
- index.html          : hasil jadi (dibuat ulang otomatis oleh deploy-github.bat)
- Mafaza_GP.png       : logo (transparan). Dipakai di kiri atas halaman, ikon tab browser, dan pratinjau WhatsApp
- Mafaza_GP_asli.png  : logo ukuran asli (arsip, tidak dipakai situs)
- deploy-github.bat   : skrip upload ke GitHub dan aktifkan Pages
- .nojekyll           : agar GitHub Pages menayangkan file apa adanya

Cara pakai:
1. Ekstrak semua isi zip ke satu folder (jangan pisahkan file).
2. Pasang Git (https://git-scm.com/download/win). Opsional: GitHub CLI (https://cli.github.com) untuk mode otomatis.
3. Klik dua kali deploy-github.bat, isi username GitHub dan nama repository.
   Skrip otomatis mengisi alamat situs ke tag pratinjau (og:image) di index.html.
4. Mode otomatis (ada GitHub CLI): repository dibuat dan Pages diaktifkan sendiri.
   Mode manual: buat repository kosong di github.com/new, lalu ikuti petunjuk di layar.
5. Situs aktif di https://USERNAME.github.io/NAMA-REPO/ dalam 1-3 menit.

Pratinjau WhatsApp:
- Judul: Mafaza GP - Generator Prompt. Deskripsi: Generator Prompt Worksheet. Gambar: Mafaza_GP.png.
- WhatsApp menyimpan pratinjau lama. Jika belum berubah, kirim link dengan tambahan ?v=2 di belakangnya.
- Gambar pratinjau harus bisa dibuka publik, jadi repository harus Public.

Untuk update: ubah index.template.html (bukan index.html), lalu jalankan lagi deploy-github.bat.


Catatan versi LKPD SMP:
- Kelas 7, 8, 9 SMP (usia 12-13, 13-14, 14-15 tahun), Kurikulum Merdeka Fase D: 18 pilihan mata pelajaran (Agama 6 versi, Pancasila, Bahasa Indonesia, Matematika, IPA, IPS, Bahasa Inggris, Informatika, PJOK, Seni dan Budaya, Prakarya, Koding dan KA, P5), 292 paket siap pakai (46 bergaya Kartun chibi, 63 beralur Pembelajaran Mendalam, 24 Kokurikuler, 6 Muatan Lokal), 47 jenis aktivitas, tombol coba lagi, dan Generator Kode (labirin, cari kata, teka-teki silang).
- Mafaza_GP_asli.png dihapus dari paket (tidak dipakai situs). Simpan arsipnya sendiri.

- Pencarian: kolom cari di Paket Siap Pakai. Daftar tema, topik, dan gaya visual menyesuaikan kelas dan mata pelajaran (tanda bintang = gaya disarankan).
- Warna: biru tua seragam SMP (dongker). Generator Kode: teka-teki silang, cari kata, sandi Caesar, labirin.

- Video tutorial YouTube (https://youtu.be/KZ8uK8YmZDI): stiker play di pojok kanan bawah; klik untuk membuka video melayang, bisa diperkecil/diperbesar, dan jika ditutup kembali menjadi stiker.
- Logo: Mafaza_GP.png (512 px, latar transparan, di bawah 300 KB agar tampil di WhatsApp) dipakai untuk ikon tab dan pratinjau WhatsApp. Mafaza_GP_asli.png adalah versi asli resolusi penuh. Jika pratinjau WhatsApp masih lama, tempel link dengan tambahan ?v=3 di belakangnya.

- Penyalinan prompt: memakai Clipboard API, lalu cadangan execCommand, lalu jendela salin manual jika browser/pratinjau memblokir. Video tutorial hanya diputar saat halaman dibuka lewat http(s); dari file lokal atau pratinjau tampil pesan.
