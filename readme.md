# PERBANDINGAN GENERALISASI TRAIN-TEST SPLIT DAN TSCV PADA LSTM UNTUK PREDIKSI HARGA BITCOIN

## Deskripsi

Repository ini berisi seluruh file pendukung penelitian skripsi mengenai Perbandingan Generalisasi Train-Test Split Dan Tscv Pada Lstm Untuk Prediksi Harga Bitcoin.

## Struktur Folder

```
Lampiran_2110651035/
│
├── hasil_preprocessing/
│   ├── bitcoinData_ASC.csv
│   ├── preprocessing_data.csv
│   ├── unseen_data.csv
│
├── traintestsplit/
│   ├── best_model_train_test.keras
│   ├── data normalisasi.csv
│   ├── hasilttsplit.csv
│   ├── layer_0_weights_bias.csv
│   ├── layer_1_weights_bias.csv
│   ├── layer_2_weights_bias.csv
│   ├── layer_3_weights_bias.csv
│   ├── layer_4_weights_bias.csv
│   ├── scaler.pkl
│   ├── sliding_window.csv
│   ├── test_data.csv
│   ├── train_data.csv
│   ├── training_history_train_test.csv
│
├── tscv/
│   ├── best_model_fold_1.keras
│   ├── best_model_fold_2.keras
│   ├── best_model_fold_3.keras
│   ├── best_model_fold_4.keras
│   ├── best_model_fold_5.keras
│   ├── data normalisasi.csv
│   ├── evaluasi_fold_1.csv
│   ├── evaluasi_fold_2.csv
│   ├── evaluasi_fold_3.csv
│   ├── evaluasi_fold_4.csv
│   ├── evaluasi_fold_5.csv
│   ├── history_trainingDevtscv.csv
│   ├── rekap_evaluasi_tscv.csv
│   ├── scaler.pkl
│   ├── sliding_window.csv
│   ├── test_data.csv
│   ├── train_data.csv
│   ├── training_history_fold_1.csv
│   ├── training_history_fold_2.csv
│   ├── training_history_fold_3.csv
│   ├── training_history_fold_4.csv
│   ├── training_history_fold_5.csv
│
├── unseentraintest/
│   ├── data_normalisasi_unseen.csv
│   ├── evaluasi_unseen.csv
│   ├── generalisasi_unseen.csv
│   ├── hasil_prediksi_unseen.csv
│   ├── sliding_window_unseen.csv
|
├── unseentscv/
│   ├── data_normalisasi_unseen.csv
│   ├── evaluasi_unseen.csv
│   ├── generalisasi_unseen.csv
│   ├── hasil_prediksi_unseen.csv
│   ├── sliding_window_unseen.csv
|
├── BitcoinData.csv
├── lstm_tscv_perfold.ipynb
├── lstm_ttsplit.ipynb
├── Split_data.ipynb
├── unseen_tscv.ipynb
├── unseen_ttsplit.ipynb
│
└── README.md
```

## Dataset

- Objek penelitian : Bitcoin (BTC-USD)
- Sumber data : investing.com
- Periode : 1 Januari 2022 – 31 Desember 2024

## Library

- Python
- Pandas
- NumPy
- TensorFlow
- Scikit-learn
- joblib
- Matplotlib

## Tahapan Penelitian

1. Pengumpulan data
2. Preprocessing
3. Normalisasi Min-Max
4. Sliding Window
5. Train-Test Split
6. Time Series Cross Validation
7. Pelatihan model LSTM
8. Best Model
9. Evaluasi menggunakan MAE, RMSE, dan MAPE
10. Penerapan Best Model pada Unseen Data
11. Analisis generalisasi

## Penulis

Nama : Aditiya Pandu Pranata
Nim  : 2110651035
Program Studi Teknik Informatika
Universitas Muhammadiyah Jember