# [Laporan Teknis Analisis Prioritas Pengembangan Solar PV_Basma Ahimsa F]

Repositori ini berisi seluruh kode program, data turunan, output visual, dan laporan teknis untuk proyek [Final Technical Assessment 2].

## 📂 Struktur Repositori
* `data/` : Berisi file data hasil olahan (`.csv`/`.xlsx`).
* `output/` : Hasil ekspor peta visual (`.png`/`.jpeg`) dan tabel ringkasan.
* `notebooks/` : File Jupyter Notebook (`.ipynb`) yang memuat seluruh proses analisis data dari awal hingga akhir.
* `laporan_teknis.pdf` : Dokumen laporan utama format PDF.

## 🚀 Cara Menjalankan Kode
1. Buka folder proyek ini menggunakan **VS Code**.
2. Pastikan ekstensi **Jupyter** sudah terinstal di VS Code Anda.
3. Jalankan file di dalam folder `notebooks` dengan urutan 'Solar_PV_Index', 'Economic_Value_Index', 'Environment_Index', dan terakhir 'MCDA' dengan menekan tombol **Run All**.

## 🛠️ Kebutuhan Sistem (Prerequisites)
Proyek ini menggunakan bahasa Python 3 dengan beberapa library utama:
* `pandas` (untuk manipulasi data)
* `matplotlib` / `seaborn` (untuk visualisasi tabel dan grafik)
* `geopandas` (jika Anda menggunakan data peta/spasial)
* `geemap` (untuk ekstraksi dan manipulasi data)
* `scikitlearn` (untuk randomforest)
