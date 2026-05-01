# World Bank GDP Analysis & Forecasting in ASEAN
Proyek Data Mining dan Analisis Runtun Waktu (Time Series) untuk menganalisis hubungan antara penetrasi internet (akses broadband, pelanggan seluler) dan pertumbuhan ekonomi (GDP per Kapita) di negara-negara ASEAN. Proyek ini juga mencakup pemodelan peramalan (forecasting) nilai GDP di masa depan.

## Key Features
- Data Extraction (API): Mengambil data indikator ekonomi makro secara otomatis dari API World Bank.
- Statistical Analysis (OLS Regression): Melakukan regresi linear berganda menggunakan Ordinary Least Squares (OLS) untuk mengukur dampak Internet Bandwidth, Mobile Subscriptions, dan Fixed Broadband terhadap GDP.
- Time Series Forecasting: Melakukan uji stasioneritas (Augmented Dickey-Fuller / ADF Test) dan membangun model Time Series untuk memprediksi GDP per Kapita di masa depan.

## Technologies & Libraries
- Language: Python
- Data Extraction: requests, World Bank API
- Data Manipulation: pandas, numpy
- Statistical Modeling & Time Series: statsmodels (OLS, ADF Test, Forecasting)
- Visualization: matplotlib

## Project Structure
- world_bank_scrap.ipynb - Script untuk menarik data dari World Bank API dan menyimpannya dalam format CSV.
- world_bank_fix.ipynb - Proses pembersihan data dan analisis regresi OLS untuk melihat korelasi antar variabel.
- Time Series.ipynb - Implementasi model peramalan runtun waktu (GDP per Kapita).
- Data UAS Datmin.xlsx - Data UAS Datmin Kelompok 8 .csv - Dataset bersih yang berisi indikator GDP, Internet, dan Pendidikan negara ASEAN.
