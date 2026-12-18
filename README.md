# PROJECT-PSD-KELOMPOK-A
Klasifikasi Jenis Biji Labu (Pumpkin Seeds) Menggunakan Algoritma Logistic Regression dan Random Forest

Proyek ini menerapkan tahapan dasar sains data (data science workflow) untuk mengklasifikasikan dua varietas biji labu (Cucurbita pepo L.), yaitu Çerçevelik dan Ürgüp Sivrisi, berdasarkan ukuran dan bentuk biji yang diekstraksi dari citra.

Dua algoritma klasifikasi dibandingkan: Logistic Regression dan Random Forest. Tahapan yang dikerjakan meliputi perumusan masalah, penelaahan data, validasi dan pembersihan data, seleksi fitur, transformasi data, penentuan label, pemodelan, serta evaluasi dan interpretasi hasil.

Dataset: Pumpkin Seeds Dataset, 2.500 observasi dan 12 fitur numerik. Analisis memakai sampel acak berstratifikasi sebanyak 200 observasi (random_state=42; 104 Çerçevelik dan 96 Ürgüp Sivrisi).
Target: Class (biner). Çerçevelik = 1 (kelas positif), Ürgüp Sivrisi = 0 (kelas negatif).
Fitur yang dipakai (5): Minor_Axis_Length, Aspect_Ration, Roundness, Solidity, Extent. Tujuh fitur lain dikeluarkan karena redundan (multikolinearitas).
Pembagian data: 80:20 (160 data latih, 40 data uji), random_state=42, stratify.

Anggota Kelompok:
1. 	Anugrah Suryaningrum (K1D025088)
2. 	Meyluna Prachi Sri Rumondang Purba (K1D025091)
3.  Zulhilmy Muhammad Ash Shidqi (K1D025095)
4.  Fauzan Taufik Ismail (K1D025108)

