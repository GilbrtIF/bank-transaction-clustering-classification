# Menjalankan proyek di Windows

Gunakan CMD di folder yang memuat kedua notebook. Python 3.12 dan ekstensi Python serta Jupyter untuk VS Code diperlukan.

```cmd
py -3.12 -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
code .
```

1. Buka `01_clustering.ipynb`. Klik **Select Kernel** dan pilih Python dari folder `.venv` proyek ini.
2. Pilih **Run All**. Notebook membaca CSV dari URL asli submission. Jika ingin menggunakan salinan sendiri, simpan CSV mentah dengan nama `data/transactions.csv` sebelum menjalankan notebook. File tersebut akan diprioritaskan.
3. Tunggu hingga dua CSV muncul di folder `data`. Buka `02_classification.ipynb`, pilih kernel yang sama dan klik **Run All**. GridSearchCV menjalankan 135 pelatihan untuk validasi silang, kemudian melatih ulang model terbaik.
4. Buka `docs/metrics.csv` untuk membandingkan hasil. Nilai bisa berubah jika sumber data diperbarui.

Kedua notebook menyimpan keluaran secara lokal. Model dibuat ulang dalam format Joblib. CSV dan model tidak perlu diunggah ke GitHub. Hindari mengunggah isi data mentah atau keluaran yang memuat identitas akun.

## Cara membaca hasil

Kolom Target adalah label yang dibentuk oleh K-Means. Nomor 0 dan 1 hanya penanda kelompok. Angka akurasi menunjukkan kemampuan meniru label tersebut. Dataset ini tidak memberikan label penipuan yang tervalidasi.
