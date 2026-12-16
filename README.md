# Advanced Machine Learning — Decision Tree & Random Forest

Tugas Pertemuan 13 | Heri Prabowo | 14250043

## Tujuan
Klasifikasi status kesehatan server dengan Decision Tree dan Random Forest serta perbandingan dengan kNN dan Pseudo-kNN.

## Eksperimen
- A1: Entropy, Information Gain, Gain Ratio dan Decision Tree manual.
- A2: Gini Split, tiga pohon dan Majority Voting manual.
- B0: Cross-check perhitungan manual dengan Python (30/30 PASS).
- B1: Scale invariance, overfitting dan pre-pruning.
- B2: Random Forest, stabilitas dan MDI feature importance.
- B3: Evaluasi empat model pada holdout resmi T12.

## Dataset
Dataset sintetis Cloud Health: 600 observasi (384 Normal, 144 Waspada, 72 Kritis). Split resmi: 450 train, 150 test. Stratified 5-fold CV hanya pada train; seed 42.

## Majority Voting (A2/B0)
| Uji | Pohon 1 | Pohon 2 | Pohon 3 | Manual | Python | Status |
|---|---|---|---|---|---|---|
| 1 | Tidak | Ya | Tidak | Tidak | Tidak | PASS |
| 2 | Ya | Tidak | Ya | Ya | Ya | PASS |

Bukti: [B0_checks.csv](results/B0_checks.csv).

## Hasil aktual Kaggle (B3)
| Model | Accuracy | Macro-F1 | Recall Kritis | FN Kritis | Median batch (ms) |
|---|---:|---:|---:|---:|---:|
| kNN Klasik | 90.67% | 87.88% | 83.33% | 3 | 5.305 |
| Pseudo Mean | 94.67% | 92.74% | 88.89% | 2 | 1.646 |
| DT Pruned | 81.33% | 76.31% | 83.33% | 3 | 0.193 |
| Random Forest | 95.33% | 93.27% | 94.44% | 1 | 222.909 |

Sumber: [summary.csv](results/T13_B3_output/summary.csv). Latensi batch 150 data, median 30 pengulangan, 3 warmup, termasuk scaling; RF n_jobs=-1. Latensi bergantung pada lingkungan.

![Confusion matrix](results/T13_B3_output/confusion.png)

![Feature importance](results/T13_B2_output/importance.png)

## Cara menjalankan
1. Clone atau unduh repository, buka terminal di root repository.
2. Buat environment: `python -m venv .venv`.
3. Aktifkan environment (Windows PowerShell: `.venv\Scripts\Activate.ps1`; Linux/macOS: `source .venv/bin/activate`).
4. Instal: `python -m pip install -r requirements.txt`.
5. Jalankan `jupyter notebook` dan buka `notebooks/T13_DT_RF.ipynb`.
6. Pada cell kode pertama, ubah `DATASET_PATH=None` menjadi `DATASET_PATH=Path('../data/dataset_sintetis_cloud_health_t12.csv')` bila working directory adalah folder notebooks; gunakan `Path('data/dataset_sintetis_cloud_health_t12.csv')` bila working directory adalah root repository. Di Kaggle, unggah satu CSV dan gunakan pencarian otomatis atau path absolut.
7. Restart Kernel dan Run All. Output baru berada di `T13_final/` relatif terhadap working directory.

## Reproducibility dan keterbatasan
Notebook asli beserta output eksekusi Kaggle dipertahankan. Environment tercatat: Python 3.13.18, scikit-learn 1.6.1, Linux x86-64. Versi dependensi lain belum tercatat secara lengkap. Dataset sintetis dan holdout yang digunakan kembali dari T12 membatasi generalisasi. Perbedaan performa bersifat empiris; signifikansi statistik bukan bagian evaluasi utama. Paket GitHub ini tidak melatih ulang model. File model joblib tidak disertakan karena dapat dihasilkan kembali melalui notebook.

## Struktur
- `data/`: dataset resmi eksperimen.
- `notebooks/`: notebook aktual Kaggle.
- `results/`: CSV, JSON, grafik dan bukti validasi asli.
- `requirements.txt`: dependensi.

## Referensi
- Breiman, L. (2001). Random Forests. Machine Learning, 45, 5–32. https://doi.org/10.1023/A:1010933404324
- Quinlan, J. R. (1986). Induction of Decision Trees. Machine Learning, 1, 81–106. https://doi.org/10.1007/BF00116251

