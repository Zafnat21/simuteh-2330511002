# SIMUTEH — Portofolio Praktikum Computer Vision (P1–P12)

Repositori ini berisi pengerjaan praktikum Computer Vision Pertemuan 1 sampai 12 (P8 UTS), studi kasus **SIMUTEH** (deteksi dan klasifikasi bercak cacar daun teh *Exobasidium vexans*), Program Studi Teknik Informatika Universitas Muhammadiyah Sukabumi.

- **Nama:** Zafnat Paaneah Matusal
- **NIM:** 2330511002
- **Kelas:** TI-7A
- **SEED dataset:** `1002`
- **Tag versi terakhir:** `v0.8-cnn`

## Struktur
- `notebook/`: notebook praktikum P1–P12 (`B1`–`B5`, `P5_tepi`, `P6_morfologi`, `P7` Segmentasi, `P9` Fitur, `P10` Geometri, `P11` Klasifikasi, `P12` CNN & Transfer Learning)
- `src/`: kode sumber modular (`buat_dataset_sintetis.py`, `utils_cv.py`, `praproses.py`, `utils_tepi.py`, `bercak.py`, `utils_segmentasi.py`, `segmentasi.py`, `fitur.py`, `simulasi.py`, `geometri.py`, `klasifikasi.py`)
- `hasil/`: tabel CSV, grafik, overlay, parameter JSON, dan model terlatih
- `requirements.txt`: versi pustaka yang dipakai

## Cara Menjalankan
1. Buka notebook di Google Colab (aktifkan GPU untuk P12).
2. Clone repositori ini, lalu masuk ke folder repo.
3. Bangkitkan dataset dengan `python src/buat_dataset_sintetis.py` (folder `data/` tidak di-commit).
4. Jalankan notebook dari awal sampai akhir (**Runtime → Restart session and run all**).

## Ringkasan Hasil P1–P12
- **P1–P4 (Citra, Histogram, Penapisan, Praproses):** Kanal R memberi kontras bercak tertinggi; penapis median 3×3 menaikkan PSNR 12 citra normal dari 31,84 ke 38,94 dB; rangkaian praproses final menaikkan KB kanal R pada 4 dari 5 kondisi (gelap +69,5%, bayangan +63,2%, kontras rendah +43,6%, normal +22,1%).
- **P5–P6 (Deteksi Tepi & Morfologi):** Canny kanal R terbaik (F1 0,971; sigma 1,0 ambang 100/200 F1 0,981); modul `bercak.py` (opening/closing SE elips 5×5 + saringan luas/kebulatan/rasio) mencapai MAE persen bercak 0,549, korelasi 0,973, dan akurasi kelas 0,867 (52/60).
- **P7 (Segmentasi):** Mask daun berbasis Otsu kanal S + perapian morfologi + isi lubang (`segmentasi.py`) serta watershed berbasis distance transform memisahkan bercak menyatu dan menurunkan galat jumlah bercak pada kelas berat.
- **P9 (Ekstraksi Fitur):** Ekstraksi 54 fitur (bentuk, warna dalam mask, GLCM, LBP, HOG, titik kunci ORB/SIFT) dan seleksi berbasis rasio Fisher menghasilkan 6 fitur terpilih paling kuat terhadap kelas dan paling tahan variasi cahaya, dengan standardisasi dihitung hanya dari data latih.
- **P10 (Transformasi Geometri & Penjajaran):** Pelurusan perspektif nampan (homografi 4 titik), normalisasi orientasi daun berbasis momen orde dua, penjajaran SIFT + RANSAC dengan pola acuan sudut nampan, pemantauan bercak berkala, dan panorama.
- **P11 (Klasifikasi KNN & SVM):** Evaluasi pembagian berstrata & pencegahan kebocoran data; penyetelan `GridSearchCV` pada pipeline `StandardScaler` + SVM/KNN dengan 6 fitur terpilih menghasilkan F1 makro tinggi dan stabil pada data uji tahap 2 maupun 60 citra P1–P10.
- **P12 (CNN & Transfer Learning):** Perbandingan CNN dari awal, augmentasi data, dan Transfer Learning MobileNetV2 (kepala & *fine-tuning* `lr=1e-5`), analisis kurva kebutuhan data dan peta oklusi, serta keputusan pendekatan akhir proyek.

## Pengungkapan Bantuan AI
Pengerjaan dibantu AI generatif untuk diskusi konsep, penyusunan draf kode tugas, dan penyusunan draf jawaban analisis. Seluruh kode dijalankan sendiri di Google Colab dengan `SEED = 1002`, hasil diperiksa, dan jawaban disesuaikan dengan keluaran sendiri.
