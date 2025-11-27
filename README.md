Overview:

Berdasarkan dataset yang berisi 10.127 baris data credit card customers,
Blue Card mendominasi transaksi (93.2%) dan mayoritas customer berasal dari kelompok pendapatan rendah–menengah (< 80K).


Attrited:

Pada nasabah Blue Card dengan pendapatan < 80K, tingkat Inactive adalah: 17.2% untuk < 40K, 15.3% untuk 40K–60K dan 13.5% untuk 60K–80K.


Key Correlations:

Customer_Age ↔ Months_on_book (r = 0.79): Korelasi tinggi. Nasabah yang lebih tua cenderung memiliki masa kepemilikan kartu lebih lama — pola ini konsisten pada kelompok pendapatan < 80K. 

Total_Trans_Amt ↔ Total_Trans_Ct (r = 0.81): Korelasi tinggi. Semakin sering bertransaksi, semakin banyak total nilai transaksinya.

Card_Category ↔ Credit_Limit & Avg_Open_To_Buy (r = 0.5): Korelasi sedang. Jenis kartu berhubungan dengan limit kredit dan sisa limit yang dapat digunakan.

Avg_Utilization_Ratio ↔ Total_Revolving_Bal (r = 0.62): Korelasi tinggi muncul karena kedua variabel memiliki hubungan langsung dalam perhitungan pemanfaatan kredit. 
Avg_Utilization_Ratio dihitung dari perbandingan antara Total_Revolving_Bal dan Credit_Limit, sehingga setiap perubahan pada saldo utang/Total_Revolving_Bal otomatis tercermin dalam nilai Avg_Utilization_Ratio.


Insights on Inactive Customers:

Blue Card, Income < 80K:

Status Inactive banyak ditemukan di berbagai kelompok usia (Customer_Age), dengan konsentrasi tertinggi pada rentang 40–60 tahun. 
Pola linear yang muncul pada Months_on_book (tenure) sekitar 36 bulan menunjukkan kemungkinan adanya periode evaluasi atau masa retensi produk yang diterapkan oleh pihak bank.

Transaction Behavior:

Mayoritas inactive adalah Low Spender (Total_Trans_Amt < 4,000 & Total_Trans_Ct < 60). Ada sedikit dari High Spender (Total_Trans_Amt 7,000–11,000 dan Total_Trans_Ct 50–90)
dan Medium Spender (Total_Trans_Amt 5,000–7,000 dan Total_Trans_Ct 50–80).

Credit Usage:

Inactive umumnya memiliki Credit_Limit < 3,000 dan Total_Revolving_Bal ≤ 2,500. 
Pada pendapatan 60K–80K, banyak yang memiliki saldo utang / Total_Revolving_Bal= 0, tetapi tetap inactive → menunjukkan rendahnya aktivitas transaksi meskipun tanpa beban utang.

Open-to-Buy Pattern:

Kebanyakan inactive memiliki Avg_Open_To_Buy < 10,000, dengan pola transaksi rendah (Total_Trans_Amt < 4,000 dan sebagian kecil 7,000–10,000). 
Beberapa nasabah pendapatan 60K–80K bahkan tetap inactive meskipun memiliki limit tersisa/Avg_Open_To_Buy > 10,000, mengindikasikan underutilization.
