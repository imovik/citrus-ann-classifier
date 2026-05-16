# 🍊 Citrus Classifier: Orange vs Grapefruit Binary Classification using Deep Learning

Proyek ini mengimplementasikan Artificial Neural Network (ANN) menggunakan framework TensorFlow dan Keras untuk mengklasifikasikan buah Jeruk (*Orange*) dan *Grapefruit* berdasarkan karakteristik fisik dan warnanya.

## 📊 Overview Dataset
Dataset ini mencakup 10.000 sampel data buah citrus dengan fitur sebagai berikut:
- **Features (X):** `diameter`, `weight`, `red`, `green`, `blue`
- **Target Label (y):** `name` (`orange` dienkripsi menjadi `1`, `grapefruit` dienkripsi menjadi `0`)

## ⚙️ Data Preprocessing Pipeline
1. **Label Encoding:** Mengubah target kategorikal menjadi biner numerik menggunakan Scikit-Learn `LabelEncoder`.
2. **Feature Scaling:** Menormalisasi seluruh fitur numerik ke dalam rentang 0-1 menggunakan `MinMaxScaler` untuk menstabilkan pergerakan Stochastic Gradient Descent (SGD).
3. **Data Splitting:** Memisahkan data dengan rasio **70% Data Latihan** dan **30% Data Pengujian** menggunakan `train_test_split`.

## 🧠 Model Architecture
Model dibangun menggunakan struktur `Sequential` dengan 3 lapisan penuh (*Fully Connected*):
- **Hidden Layer 1:** Dense (32 units, activation='relu', input_shape=(5,))
- **Hidden Layer 2:** Dense (32 units, activation='relu')
- **Output Layer:** Dense (1 unit, activation='sigmoid') -> Mengeluarkan probabilitas klasifikasi biner.

## 🏋️ Training Configuration
- **Optimizer:** Stochastic Gradient Descent (`sgd`)
- **Loss Function:** `binary_crossentropy`
- **Metrics:** `accuracy`
- **Total Iterasi:** 100 Epochs

## 📈 Performance & Evaluation
Model dievaluasi menggunakan data uji (`X_test`) dengan ukuran `batch_size=1` untuk mendapatkan metrik *Loss* dan *Accuracy* yang riil guna memastikan model bersifat *goodfit*.
