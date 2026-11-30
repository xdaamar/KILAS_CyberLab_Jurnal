\# Jurnal Belajar Web Pentest: Negative Item Balancing di LuxeVault



\* \*\*Tanggal:\*\* 30 November 2026

\* \*\*Nama Lab:\*\* LuxeVault High-End Boutique

\* \*\*Metode:\*\* Manual Web Interaction (tanpa tool otomasi)

\* \*\*Flag Ditemukan:\*\* `KILAS{b1z\_10g1c\_pr1c3\_t4mp3r\_lux3\_88f12d}`

\* \*\*Topik:\*\* Business Logic Vulnerability, Parameter / Quantity Manipulation, Negative Item Balancing.



\---



\## 1. Ringkasan Skenario \& Celah Utama



Di lab \*\*LuxeVault High-End Boutique\*\*, akun memiliki saldo awal \*\*Rp 500.000\*\*, sedangkan jam tangan \*\*Royal Tourbillon Diamond Edition\*\* berharga \*\*Rp 150.000.000\*\*.



Akar masalahnya ada pada \*\*validasi sisi server (`backend`)\*\*:



\* Server menerima nilai `quantity` dari sisi klien tanpa memastikan nilainya harus berupa bilangan bulat positif (`quantity > 0`).

\* Akibatnya, nilai `quantity` negatif (`-1`) ikut dihitung oleh rumus subtotal/total belanja.

\* Ketika digabungkan dengan item bernilai positif (`1`), kedua nilai saling meniadakan (\*balancing\*) sehingga total tagihan turun menjadi \*\*Rp 0\*\*, padahal transaksi tetap bisa diproses dan menghasilkan \*\*1 unit jam tangan\*\* beserta \*\*sertifikat VIP\*\*.



\---



\## 2. Langkah-Langkah Penyelesaian (Step-by-Step)



\### Langkah 1: Memahami Kondisi Awal \& Target



\* \*\*Saldo awal:\*\* Rp 500.000

\* \*\*Harga item target (\*Royal Tourbillon Diamond Edition\*):\*\* Rp 150.000.000

\* \*\*Tujuan:\*\* Membeli jam tangan tersebut sampai transaksi berhasil dan memperoleh sertifikat VIP.



\### Langkah 2: Menambahkan Item dengan `QTY = -1` ke Keranjang



\* Mengubah nilai `quantity` (`QTY`) menjadi `-1` lalu memasukkannya ke keranjang belanja.

\* Secara matematis, jika harga satuan adalah `Rp 150.000.000` dan `quantity` adalah `-1`, maka kontribusi baris tersebut menjadi `-Rp 150.000.000`.



\### Langkah 3: Menyeimbangkan dengan Pembelian `1` Unit (`Negative Item Balancing`)



\* Menambahkan/mengatur pembelian `1` unit (`+Rp 150.000.000`) bersama entri `-1` (`-Rp 150.000.000`).

\* Perhitungan total akhir saling mengurangi:



$$\\text{Rp } 150.000.000 \\times 1 + \\text{Rp } 150.000.000 \\times (-1) = \\text{Rp } 0$$





\* Karena server tidak menolak `quantity` negatif maupun total akhir `Rp 0` (yang masih berada di bawah batas saldo awal `Rp 500.000`), keranjang tetap valid untuk di-\*checkout\*.



\### Langkah 4: Menyelesaikan Checkout \& Mengambil Flag



\* Melakukan proses \*checkout\* / pembayaran hingga transaksi dinyatakan berhasil.

\* Mengakses sertifikat VIP / halaman hasil transaksi dan mendapatkan flag:

`KILAS{b1z\_10g1c\_pr1c3\_t4mp3r\_lux3\_88f12d}`



\---



\## 3. Kenapa Celah Ini Berbahaya \& Bagaimana Cara Memperbaikinya?



\* \*\*Dampak di dunia nyata:\*\* Pada aplikasi \*e-commerce\* atau \*fintech\*, \*logic flaw\* seperti ini bisa menyebabkan kerugian finansial langsung—mulai dari barang gratis, saldo tidak terpotong semestinya, hingga manipulasi \*refund\*/tagihan.

\* \*\*Perbaikan di sisi server:\*\*

1\. Validasi `quantity` harus berupa bilangan bulat positif (`quantity >= 1`) langsung di \*backend\* (jangan hanya mengandalkan atribut `min="1"` di HTML \*frontend\*).

2\. Hitung ulang seluruh harga dan \*subtotal\* di server berdasarkan ID produk resmi dari \*database\*, lalu pastikan total akhir dan pemotongan saldo divalidasi secara atomik saat \*checkout\*.





