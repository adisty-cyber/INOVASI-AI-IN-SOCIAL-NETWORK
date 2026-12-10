# Deteksi Emosi pada Komentar Media Sosial Berbahasa Indonesia

Proyek UAS Pengantar Kecerdasan Buatan (tema: AI di social network).

## Deskripsi
Sistem ini merupkakan Media untuk mengklasifikasi emosi (anger, fear, happy, love, sadness) dari teks komentar
menggunakan TF-IDF dengan Naive Bayes, Logistic Regression, dan SVM. Sistem ini mempermudah untuk menganalisis emosi dengan mudah dan cepat. Sistem ini menggunakan pemrograman python via Visual Studio Code.

## Cara Menjalankan
```bash
python -m venv venv
venv\Scripts\activate          # Mac/Linux: source venv/bin/activate
pip install -r requirements.txt
python src/train.py            # melatih model
streamlit run app.py           # demo
```

## Dataset
Lihat `data/README.md`.

## Hasil
(isi tabel perbandingan model dan confusion matrix di sini)

## Etika
Model hanya memperkirakan emosi dari teks, bukan membaca perasaan asli seseorang.

## Anggota Kelompok
1. Adistya Trias Romadhona (21108052610001)
2. Amel Galuh Lukhita (21108052610012)
3. Aziz Sugiyantoro Putro (21108052610022)
4. Chelsea Novita Aulia (21108052610029)
