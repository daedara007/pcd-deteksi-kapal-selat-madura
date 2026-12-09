# Deteksi & Analisis Sebaran Ukuran Kapal — Selat Madura (Sentinel-1 IW GRD)

**Kelompok 10 — Tugas Besar Pengolahan Citra Digital (ITK)**
- **Kevin Jonathan Wijaya (11241040)** — Tahap 4–5 (CA-CFAR & CCL *from scratch*, perbandingan Otsu, uji sensitivitas lintas 3 tanggal, ekstraksi fitur ukuran/tekstur) & Pengelolaan Repo Git
- **Muhammad Wisnu Wardhana (11241063)** — Tahap 1–3 (Akuisisi data Sentinel-1, metadata, eksplorasi dataset, prapemrosesan SAR)
- **Tiara Saparang (11241085)** — Tahap 6–7 (Ground truth manual 180 kandidat + blind tiles, representasi kontur & peta kepadatan, evaluasi metrik & analisis galat)

> **Branch Repository:**
> - **`main`** — Pipeline utama Tugas Besar (**Tahap 1–7**, versi standar yang dinilai sesuai proposal).
> - **`ml-post-cfar`** — Cabang eksperimen tambahan (**Tahap 8**: filter *false positive* pasca-CA-CFAR berbasis *Machine Learning* dengan validasi *Spatial Block `GroupKFold`* & *Leave-One-Date-Out*).

---

## Struktur Proyek
- `Tahap_1_3_Selat_Madura_Colab.ipynb` — Akuisisi, metadata (`metadata_scenes.csv`), eksplorasi dataset, AOI clip, *static masking*, Lee 5×5 & Median 3×3, ENL.
- `Tahap_4_5_Selat_Madura_Colab.ipynb` — 2D CA-CFAR *from scratch*, perbandingan Otsu, uji sensitivitas 3 tanggal, Two-Pass CCL *from scratch*, ekstraksi fitur ukuran (`Panjang_m`, `Lebar_m`, `Perimeter_m`, `Kekompakan` bebas clamp, `Eksentrisitas`, tekstur `GLCM`), Freeman Chain Code.
- `Tahap_6_7_Selat_Madura_Colab.ipynb` — Fourier Descriptor, tabel atribut lengkap, peta kepadatan, analisis P3 antar tanggal, lembar verifikasi kandidat, generator *blind verification tiles* (`outputs/tahap7/blind_tiles/`), & evaluasi ground truth.
- `Dataset/GeoJson/selatmadura.geojson` — Batas Area of Interest (AOI) Selat Madura.
- `outputs/` — Seluruh tabel CSV, grafik PNG, peta deteksi/kepadatan, dan lembar verifikasi.
- `requirements.txt` — Daftar pustaka dan versi Python yang teruji.

---

## Cara Menjalankan Proyek

### 1. Menjalankan di Lokal
```bash
pip install -r requirements.txt
# Letakkan 3 arsip Sentinel-1 hasil ekspor Copernicus Browser (*.zip) ke folder Dataset/
jupyter nbconvert --to notebook --execute --inplace Tahap_1_3_Selat_Madura_Colab.ipynb
jupyter nbconvert --to notebook --execute --inplace Tahap_4_5_Selat_Madura_Colab.ipynb
jupyter nbconvert --to notebook --execute --inplace Tahap_6_7_Selat_Madura_Colab.ipynb
```

### 2. Menjalankan di Google Colab
1. Unggah file `.zip` citra mentah Sentinel-1 dan `Dataset/GeoJson/selatmadura.geojson` ke folder Google Drive `MyDrive/PCD/Tubes_PCD/Dataset/` (atau clone repo ini lalu siapkan folder `Dataset/`).
   - *Tautan Google Drive dataset bersama:* `<tambahkan URL Drive share link tim di sini setelah set akses Anyone with the link (Viewer)>`
2. Jalankan notebook secara berurutan: `Tahap_1_3` → `Tahap_4_5` → `Tahap_6_7`.

> **Catatan Dataset:** File `.zip` citra mentah Sentinel-1 dan folder `processed/*.tif` tidak di-commit ke GitHub karena ukuran file besar. Data berasal dari ekspor Copernicus Browser (`Gamma0 linear`, piksel `8,35 × 8,29 m` pada `EPSG:4326`), dengan metadata katalog resmi ESA Copernicus Dataspace (`Sentinel-1D`, lintasan tunggal `DESCENDING Rel. Orbit 3`, akuisisi `~22:08 UTC` / `05:08 WIB`) tercatat lengkap di `outputs/tahap1/metadata_scenes.csv`.
>
> **Reprodusibilitas & Seed Acak:** Tahap 1–7 sepenuhnya deterministik (tidak memakai generator angka acak; pemartisian grid Full-AOI 5×5 bersifat deterministik berurutan). Pada branch eksperimen `ml-post-cfar` (`Tahap 8`), seluruh pemisahan lipatan CV, klasifikator (`RandomForestClassifier`, `SVC`, `LogisticRegression`, `GradientBoostingClassifier`), dan *permutation importance* dikunci dengan `random_state=42`.
>
> **Pemetaan Akun GitHub & Kontributor:** Ketiga anggota kelompok tercatat resmi di tab *Contributors* GitHub melalui riwayat commit dan trailer `Co-authored-by`:
> - `daedara007` → **Kevin Jonathan Wijaya (11241040)**
> - `nirvanaguys` → **Muhammad Wisnu Wardhana (11241063)**
> - `TiaraSaparang` → **Tiara Saparang (11241085)**

---

## Log Kontribusi Mingguan Tim (Minggu 12–16)
| Minggu | Anggota | Aktivitas & Luaran | Bukti / Berkas |
| :--- | :--- | :--- | :--- |
| Mg 12–13 | Tim (Wisnu, Kevin, Tiara) | Penentuan topik, penyesuaian AOI Selat Madura pasca-Asistensi 1, akuisisi 3 tanggal Copernicus Browser, penyusunan proposal. | `Dataset/GeoJson/selatmadura.geojson`, `docs/proposal_pcd (1).docx` |
| Mg 13–14 | Muhammad Wisnu Wardhana (`nirvanaguys`) | Tahap 1–3: metadata resmi katalog Copernicus, eksplorasi statistik `VV/VH`, *static mask*, perbandingan ENL `Lee 5×5` vs `Median 3×3`. | `Tahap_1_3_Selat_Madura_Colab.ipynb`, `outputs/tahap1–3/` |
| Mg 14–15 | Kevin Jonathan Wijaya (`daedara007`) | Tahap 4–5 & Git: `CA-CFAR` & `Two-Pass CCL` *from scratch*, uji sensitivitas 3 tanggal & F1, `GLCM` + `Eksentrisitas`, alat klik & sensus 141 titik Full-AOI, eksperimen ML (`ml-post-cfar`), penyusunan laporan. | Commits `b776a84..facbcfc` (`main`), `45e19e2..4d2e242` (`ml-post-cfar`) |
| Mg 14–15 | Tiara Saparang (`TiaraSaparang`) | Tahap 6–7: verifikasi GT 180 kandidat (`137 TP`, `43 FP`, `4 dobel`), `Chain Code` & `Fourier Descriptor`, peta kepadatan, analisis P3 & sumber galat. | `outputs/tahap5/kandidat_ground_truth_label.csv`, `outputs/tahap6–7/` |

---

## Panduan Verifikasi Ground Truth Manual (Untuk Tim)

### A. Verifikasi Kandidat (`180` objek — Sudah Selesai: `137 TP`, `43 FP`)
1. Lembar visual tersedia di `outputs/tahap7/lembar_verifikasi_*.png`.
2. Label tersimpan pada `outputs/tahap5/kandidat_ground_truth_label.csv` (`1` = Kapal Asli, `0` = Bukan Kapal / Clutter / Fragmen `"dobel"`).

### B. Verifikasi *Blind Grid* Full-AOI (`outputs/tahap7/alat_anotasi_blind_tiles.html` — Untuk Sensus `FN`, `Recall`, & Otsu)
1. Buka `outputs/tahap7/alat_anotasi_blind_tiles.html` di browser (klik dua kali di Explorer). Tersedia **75 grid tile (`5 × 5` non-overlapping per tanggal, `500 × 500` px)** yang mencakup `100%` area Selat Madura **tanpa overlay CFAR**.
2. Klik tiap kapal putih terang yang terlihat (atau tekan **Spasi** untuk menandai kosong & langsung lanjut tile berikutnya), lalu simpan hasilnya ke `outputs/tahap7/ground_truth_tile_kapal.csv`.
3. Jalankan ulang sel **2B** pada `Tahap_6_7_Selat_Madura_Colab.ipynb` untuk mencocokkan **koordinat global citra** guna menghitung **`TP`, `FP`, `FN`, `Precision`, `Recall`, dan `F1-Score`** untuk **CA-CFAR** dan **Otsu Global** (`outputs/tahap7/evaluasi_tile_cfar_vs_otsu.csv`).
