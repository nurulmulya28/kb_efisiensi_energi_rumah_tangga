# Keterangan Data

## Sumber dan lisensi
- Asal data: dataset publik "Energy-consumption-prediction" (berkas `Energy_consumption.csv`) di Kaggle, pengunggah `mrsimple07`. Datanya sintetis (dibuat dengan NumPy dan Python), bukan hasil pengukuran rumah nyata.
- Tautan: https://www.kaggle.com/datasets/mrsimple07/energy-consumption-prediction
- Lisensi: [ISI LISENSI SESUAI TULISAN "License" DI PANEL KANAN HALAMAN KAGGLE]
- Alasan memakai data sintetis: data konsumsi listrik rumah tangga yang nyata dan terbuka sulit didapat, sedangkan dataset ini bersifat publik dan memuat suhu, okupansi, HVAC, dan konsumsi energi, sehingga cukup untuk mendemonstrasikan sistem cerdas klasifikasi dan penalaran berbasis aturan.

## Perbedaan berkas ini dengan berkas asli Kaggle
Berkas `DATASET_Efisiensi_Energi_Rumah_Tangga.xlsx` adalah hasil olahan dari berkas Excel yang saya terima, bukan salinan langsung CSV Kaggle. Setelah dibandingkan dengan CSV asli, hasilnya:
- Kolom `Timestamp`, `Occupancy`, serta `HVAC` dan `Lighting` (versi 0/1 dari On/Off) sama dengan aslinya. `Temperature`, `Humidity`, `SquareFootage`, dan `EnergyConsumption` sama dengan aslinya, hanya dibulatkan ke 2 desimal (selisih paling besar 0,005).
- Kolom `RenewableEnergy` **berbeda pada 300 dari 1.000 baris**. Pada 39 baris, nilainya kosong di berkas Excel yang saya terima lalu saya isi median (10,37), padahal CSV asli Kaggle memiliki nilainya. Pada 261 baris lain, titik desimal bergeser (misalnya 17,63 menjadi 1,76) akibat kerusakan format angka pada berkas Excel tersebut dan tidak terdeteksi saat perbaikan.
- Dampak: `RenewableEnergy` adalah fitur dengan pengaruh kecil pada model, sehingga kesimpulan utama (Temperature, HVAC, dan Occupancy paling berpengaruh) kemungkinan tidak berubah, tetapi angka akurasi dan F1 bisa sedikit berbeda jika memakai data asli. Ini saya catat sebagai keterbatasan penelitian.

## Pengolahan yang dilakukan
1. Format angka desimal pada berkas Excel yang diterima rusak, lalu diperbaiki berdasarkan rentang nilai yang lazim (perbaikan ini tidak sempurna, lihat bagian di atas).
2. `HVAC` dan `Lighting` diubah menjadi 0/1. `Hour` dan `IsWeekend` dihitung ulang dari `Timestamp`.
3. `DayOfWeek` dan `Holiday` dibuang karena tidak konsisten dengan `Timestamp`.
4. 39 nilai `RenewableEnergy` yang kosong pada berkas Excel diisi median (10,37); kolom `RenewableEnergy_Imputed` menandai barisnya.
5. `Label` dibuat dari tersil `EnergyConsumption`: Efisien <= 73,31; Sedang <= 80,51; Boros > 80,51.

## Kolom
Lihat sheet `Keterangan` pada berkas Excel.

## Privasi
Data tidak memuat identitas pribadi.
