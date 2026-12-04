# AI Workforce Data Warehouse

## Tentang Proyek
Proyek ini membangun **AI Workforce Data Warehouse** untuk mengintegrasikan dan menganalisis data terkait transformasi tenaga kerja, PHK di sektor teknologi, tren pasar kerja AI, serta tren gaji.

Proyek menerapkan konsep *data warehouse* dan proses ETL (Extract, Transform, Load) untuk menyiapkan data agar dapat digunakan dalam analisis dan pelaporan.

## Tujuan
- Menganalisis tren transformasi tenaga kerja dan PHK di sektor teknologi.
- Mengeksplorasi tren pekerjaan yang berkaitan dengan AI dan pola gaji.
- Merancang model data warehouse menggunakan pendekatan **Star Schema**.
- Melakukan proses ETL menggunakan Python.
- Menyimpan data terstruktur ke PostgreSQL dan menyiapkan query analitis.
- Menyajikan hasil analisis melalui visualisasi atau dashboard.

## Sumber Dataset
Dataset diambil dari Kaggle:

[Global AI Workforce Transformation 2000–2036](https://www.kaggle.com/datasets/abdulmaliklodhra/global-ai-workforce-transformation-2000-2036)

File dataset tidak disertakan dalam repository. Silakan unduh dari sumber Kaggle sesuai petunjuk pada `data/README.md`.

## Teknologi dan Tools
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- PostgreSQL
- SQL
- Google Colab / Jupyter Notebook
- Atoti (jika digunakan pada notebook akhir)

## Alur Proyek
1. Mengunduh dan memuat dataset.
2. Melakukan eksplorasi data (EDA).
3. Memeriksa kualitas data dan melakukan pembersihan.
4. Melakukan transformasi dan integrasi data (ETL).
5. Merancang Star Schema, termasuk tabel fakta dan dimensi.
6. Membuat dan mengisi tabel data warehouse.
7. Menjalankan query analitis.
8. Membuat visualisasi untuk mendukung analisis.

## Struktur Repository
```text
ai-workforce-data-warehouse/
├── README.md
├── DataWarehouse.ipynb
├── requirements.txt
├── .gitignore
├── data/
│   └── README.md
├── docs/
│   └── star_schema.png
└── sql/
    ├── create_tables.sql
    └── analytical_queries.sql
```

## Cara Menjalankan
1. Unduh atau *clone* repository ini.
2. Buka `DataWarehouse (2).ipynb` melalui Google Colab atau Jupyter Notebook.
3. Siapkan Kaggle API Token dan simpan di Google Colab Secrets dengan nama `KAGGLE_API_TOKEN`. Jangan menambahkan token ke notebook atau repository.
4. Jalankan notebook dari awal secara berurutan untuk mengunduh dataset dan menjalankan proses analisis.
5. Jika notebook menggunakan PostgreSQL, siapkan koneksi database dan sesuaikan konfigurasi koneksi secara lokal.
6. Ikuti instruksi pada setiap bagian notebook.

## Catatan
- Dataset dan kredensial tidak disimpan di repository ini.
- Hasil dan tahapan proyek dapat diperbarui mengikuti versi notebook terakhir.
- Pastikan seluruh cell notebook sudah berhasil dijalankan sebelum menggunakan hasilnya sebagai laporan final.

## Penulis
Mahasiswa Sains Data | Minat Data Engineering, Data Analytics, dan Machine Learning
