# Progress Report Pra-UTS SIMUTEH | Zafnat Paaneah Matusal (2330511002)

1. Masalah dan pengguna: penilaian mutu daun teh oleh petugas sortir kelompok tani; keluaran kelas mutu, persen bercak, dan jumlah bercak.
2. Data citra dan izinnya: 60 citra sintetis (SEED 1002), 3 kelas x 5 kondisi cahaya; rencana akuisisi foto nyata dan izin: foto daun teh dari kebun mitra dengan izin kelompok tani, wajah dan identitas tidak direkam, data hanya dipakai untuk praktikum
3. Rangkaian praproses: {"lebar": 640, "gamma": "auto", "clahe_clip": 1.0, "clahe_tile": 4, "clahe_otomatis": true, "batas_tidak_rata": 0.65, "penapis": "median", "kernel": 3, "sigma": 1.0, "tajam_k": 0.0}
4. Hasil segmentasi: metode mask daun terbaik = Otsu S + dirapikan (rerata IoU 0.994,
   kondisi terburuk kontras_rendah = 0.985);
   rangkaian P7: akurasi kelas 0.967, galat persen bercak 0.207,
   galat jumlah bercak 0.22, IoU bercak 0.794.
5. Umpan balik mitra atas overlay (hasil/p7_overlay_panel.png): belum diperoleh, overlay disiapkan untuk ditunjukkan kepada petugas sortir pada pertemuan berikutnya
6. Risiko dan rencana sesudah UTS: risiko utama adalah perbedaan foto nyata dengan citra sintetis pada latar, cahaya, dan daun yang tumpang tindih; rencana sesudah UTS adalah menguji rangkaian pada foto nyata lalu melanjutkan ekstraksi fitur dan klasifikasi pada P9 sampai P12
