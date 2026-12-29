# Peramalan Volatilitas IHSG dengan LSTM

Proyek Akhir D4 Statistika Bisnis ITS. Volatilitas IHSG (Yang-Zhang) diramalkan dengan LSTM menggunakan variabel makroekonomi dan sentimen berita CNBC Indonesia, periode 2 Januari 2020 sampai 30 Juni 2026.

## Urutan notebook
1. 01_scraping_cnbc: pengambilan dan pembersihan berita
2. 02_analisis_sentimen: skor sentimen IndoRoBERTa
3. 03_volatilitas_ihsg: volatilitas Yang-Zhang dan penggabungan data
4. 04_pemodelan_lstm: pemodelan, evaluasi, uji Diebold-Mariano, dan peramalan

Dijalankan di Google Colab; sesuaikan variabel FOLDER dengan lokasi data.
