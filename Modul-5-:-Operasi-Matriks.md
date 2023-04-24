# 1. Definisi Operasi Matriks
Operasi pada matriks adalah sekumpulan operasi matematika yang yang diterapkan kepada susunan nilai yang disusun dalam bentuk tabel 2 dimensi yang terdiri dari baris dan kolom. Adapun operasi matriks ini sendiri digunakan untuk menyelesaikan banyak permasalahan seperti sistem persamaan linear dan menghitung statistik. 

Contoh dari Matriks adalah sebagai berikut:

![](https://thumbs.gfycat.com/FamousAshamedImperialeagle-size_restricted.gif)

Eh salah😅

![](https://i0.wp.com/rumushitung.com/wp-content/uploads/2014/07/ordo-matriks.jpg?ssl=1)

Dapat kita lihat pada contoh di atas, matriks adalah sekumpulan nilai dalam bentuk 2 dimensi yang disusun dalam baris dan kolom. Dalam implementasinya di python, kita akan menggunakan array multimensional pada numpy yang telah dipelajari pada pertemuan sebelumnya. Adapun yang akan kita pelajari hari ini terdiri dari:
1. Membuat matriks
2. Operasi matrix dengan bilangan skalar
3. Penjumlahan matriks
4. Pengurangan matriks
5. Perkalian matriks
6. Transpose matriks
7. Invers matriks
8. Determinan matriks
9. Penyelesaian persamaan linear menggunakan matriks

# 2. Operasi Matriks
### 2.1 Membuat Matriks
Untuk membuat matriks dapat kita lakukan dengan membuat array 2 dimensi menggunakan library numpy. Mungkin sudah diketahui bahwa untuk membuat multidemensional array dapat dilakukan dengan:
```Python
a = np.array([[baris 1],[baris 2]])
```
Namun agar pendefinisiannya lebih ke matriks matriks an kita dapat mendefinisikan/membuat matrik dengan sebagai berikut:
```Python
a = np.matrix([[baris 1],[baris 2]])
a = np.matrix([[9,10],[11,12]])

# Atau

a = np.matrix('baris 1;baris 2;baris 3')
b = np.matrix('1,2;3,4;5,6')
```
Output:
```
[[ 9 10]
 [11 12]]

[[1 2]
 [3 4]
 [5 6]]
```