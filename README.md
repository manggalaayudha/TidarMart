# TidarMart Data Platform

## Analitik Big Data End-to-End pada Resource Terbatas

Proyek Akhir Praktikum Big Data
Program Studi Teknologi Informasi
Fakultas Teknik
Universitas Tidar
2026

## Identitas Pengembang

- Nama: Bagus Manggala Yudha
- NPM: 2505060057
- Varian: 1
- Seed: 60057

## Deskripsi Proyek

TidarMart Data Platform merupakan prototipe sistem Big Data
end-to-end untuk mengolah lebih dari dua juta baris data
e-commerce menggunakan sumber daya komputasi terbatas.

Sistem mencakup penyimpanan terdistribusi, data profiling,
ETL, analitik batch, penyimpanan NoSQL, pemrosesan streaming,
Machine Learning, serta integrasi prediksi risiko pembatalan
pesanan secara real-time.

## Teknologi

- Ubuntu 22.04.5 LTS
- Python 3.11.16
- Hadoop 3.4.3
- PySpark 3.5.9
- MongoDB 8.0.34
- PyMongo 4.19.0
- JupyterLab 4.6.3
- Spark SQL
- Spark Structured Streaming
- Spark MLlib
- Matplotlib

## Konfigurasi Spark

- Application Name: TidarMart
- Master: local[2]
- Driver Memory: 1536m
- Shuffle Partitions: 4
- Adaptive Query Execution: true
- HDFS Replication: 1

## Dataset

- Transaksi batch: 2.010.000 record
- Pelanggan: 50.000 record
- Produk: 5.000 record
- Transaksi streaming: 100.500 record
- Total: 2.165.500 record
- Format: CSV dan JSON
- Jumlah file: 26

## Tahapan Implementasi

1. HDFS Data Ingestion
2. Data Quality Profiling
3. ETL and Parquet Storage
4. Batch Analytics
5. MongoDB Integration
6. Structured Streaming
7. Machine Learning
8. Integration and Performance Optimization

## Hasil Utama

- Transaksi bersih: 1.992.974 record
- Penghematan penyimpanan Parquet: 76,53%
- Pelanggan penyumbang sekitar 80% omzet: 34,25%
- Pelanggan terindikasi churn: 7.075
- Profil pelanggan MongoDB: 49.371 dokumen
- Transaksi streaming bersih: 99.617 record
- Prediksi pesanan berisiko tinggi: 41.505

## Machine Learning

### Classification

Prediksi risiko pembatalan pesanan menggunakan Logistic
Regression dan Random Forest.

| Model | AUC | Accuracy | F1-Score |
| --- | --- | --- | --- |
| Logistic Regression | 0.6122 | 0.6010 | 0.6387 |
| Random Forest | 0.6102 | 0.5875 | 0.6273 |

Logistic Regression dipilih untuk integrasi prediksi streaming
berdasarkan hasil evaluasi model.

### Clustering

Segmentasi pelanggan menggunakan K-Means berdasarkan
Recency, Frequency, dan Monetary (RFM).

- Optimal K: 2
- Validation Silhouette Score: 0.9012
- Testing Silhouette Score: 0.8963
- Regular Customers: 47.016
- High-Value Loyal Customers: 1.981

Seluruh model final disimpan pada HDFS dan dapat dimuat
kembali menggunakan Spark MLlib.

## Menjalankan Proyek

1. Aktifkan environment conda bigdata.
2. Pastikan Hadoop dan MongoDB berjalan.
3. Siapkan dataset menggunakan generator yang disediakan.
4. Jalankan JupyterLab dari direktori proyek.
5. Buka notebook 2505060057_BagusManggalaYudha_Proyek.ipynb.
6. Jalankan seluruh cell secara berurutan.

Dataset dan model hasil pelatihan tidak disertakan dalam
repository karena dapat dihasilkan kembali melalui notebook.

## Development Roadmap

- [x] Environment Preparation
- [x] HDFS Validation
- [x] MongoDB Validation
- [x] Dataset Generation
- [x] Notebook Initialization and Validation
- [x] HDFS Data Ingestion
- [x] Data Profiling
- [x] ETL and Data Cleaning
- [x] Batch Analytics
- [x] RFM and Pareto Analysis
- [x] MongoDB Integration
- [x] Structured Streaming
- [x] Machine Learning
- [x] Customer Segmentation
- [x] Streaming Prediction
- [x] Performance Evaluation
- [x] Data Visualization
- [x] Notebook Refactoring
- [x] End-to-End Testing
- [x] Final Report
- [x] Presentation Slides
- [x] Demo Video
- [x] Final Submission

## Project Status

Completed.

All eight implementation stages, end-to-end testing,
final report, presentation slides, demo video, and
final submission have been completed.

## Version

v1.0.0 - Final Release
