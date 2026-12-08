# Deteksi & Analisis Sebaran Ukuran Kapal — Selat Madura (Sentinel-1 IW GRD)

**Kelompok 10 — Tugas Besar Pengolahan Citra Digital (ITK)**
- **Kevin Jonathan Wijaya (11241040)** — Tahap 4–5 (CA-CFAR & CCL *from scratch*, perbandingan Otsu, uji sensitivitas, ekstraksi fitur ukuran) & Pengelolaan Repo Git
- **Muhammad Wisnu Wardhana (11241063)** — Tahap 1–3 (Akuisisi data Sentinel-1, metadata, eksplorasi dataset, prapemrosesan SAR)
- **Tiara Saparang (11241085)** — Tahap 6–7 (Ground truth manual 100–200 objek, representasi kontur & peta kepadatan, evaluasi metrik & analisis galat)

---

## Struktur Proyek
- `Tahap_1_3_Selat_Madura_Colab.ipynb` — Akuisisi, metadata, eksplorasi dataset, AOI clip, static masking, Lee 5×5 & Median 3×3, ENL.
- `Tahap_4_5_Selat_Madura_Colab.ipynb` — 2D CA-CFAR *from scratch*, perbandingan Otsu, uji sensitivitas, Two-Pass CCL *from scratch*, ekstraksi fitur ukuran kapal (Stasolla & Greidanus, 2016), Freeman Chain Code.
- `Tahap_6_7_Selat_Madura_Colab.ipynb` — Fourier Descriptor, tabel atribut lengkap, peta kepadatan, analisis perubahan antar tanggal (P3), lembar verifikasi & evaluasi ground truth.
- `Tahap_8_ML_PostCFAR_Selat_Madura_Colab.ipynb` *(branch `ml-post-cfar`)* — Eksperimen lanjutan filter *false positive* pasca-CA-CFAR menggunakan *Machine Learning* berbasis fitur (`Logistic Regression`, `SVM RBF`, `Random Forest`, `Gradient Boosting`) dengan validasi *Stratified 5-Fold* & *Leave-One-Date-Out*.
- `Dataset/GeoJson/selatmadura.geojson` — Batas Area of Interest (AOI) Selat Madura.
- `outputs/` — Seluruh tabel CSV, grafik PNG, peta deteksi/kepadatan, lembar verifikasi, dan hasil eksperimen ML (`outputs/tahap8/`).

> **Catatan Dataset:** File `.zip` citra mentah Sentinel-1 dan folder `processed/*.tif` tidak di-commit ke GitHub karena ukuran file besar; seluruhnya tersedia di folder Google Drive bersama `PCD/Tubes_PCD`.

---

## Panduan Verifikasi Ground Truth Manual (Untuk Tim)
1. Buka 3 lembar gambar kandidat di folder `outputs/tahap7/`:
   - `lembar_verifikasi_2026-07-05.png` (83 kandidat)
   - `lembar_verifikasi_2026-07-17.png` (58 kandidat)
   - `lembar_verifikasi_2026-07-29.png` (39 kandidat)
2. Buka `outputs/tahap5/kandidat_ground_truth_label.csv` (di Google Sheets / Excel / VS Code).
3. Cocokkan kode di atas tiap kotak (`K001`, `K002`, ...) dengan kolom `ID_Kapal`, lalu isi kolom `Label_Manual_GT`:
   - `1` = **Kapal Asli (TP)** — tampak terang/kontras terhadap laut gelap.
   - `0` = **Bukan Kapal / Noise / Pecahan Dobel (FP)** — bintik redup *sea clutter* atau fragmen terpisah.
4. *(Opsional)* Cek `outputs/tahap5/peta_deteksi_kapal_*.png`; jika ada kapal terang yang tidak dilingkari cyan, catat jumlahnya di `outputs/tahap7/ground_truth_fn.csv` (`Tanggal,Jumlah_FN`).
5. Setelah CSV selesai diisi, jalankan ulang **Cell 8** di `Tahap_6_7_Selat_Madura_Colab.ipynb` untuk menghitung **TP, FP, FN, Presisi, Recall, F1, IoU, dan Akurasi Keseluruhan**.
