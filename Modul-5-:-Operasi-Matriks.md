# 1. Definisi Operasi Matriks
Operasi pada matriks adalah sekumpulan operasi matematika yang yang diterapkan kepada susunan nilai yang disusun dalam bentuk tabel 2 dimensi yang terdiri dari baris dan kolom. Adapun operasi matriks ini sendiri digunakan untuk menyelesaikan banyak permasalahan seperti sistem persamaan linear dan menghitung statistik. 

Contoh dari Matriks adalah sebagai berikut:

![](https://thumbs.gfycat.com/FamousAshamedImperialeagle-size_restricted.gif)

Eh salah😅

![](https://i0.wp.com/rumushitung.com/wp-content/uploads/2014/07/ordo-matriks.jpg?ssl=1)

Dapat kita lihat pada contoh di atas, matriks adalah sekumpulan nilai dalam bentuk 2 dimensi yang disusun dalam baris dan kolom. Dalam implementasinya di python, kita akan menggunakan array multimensional pada numpy yang telah dipelajari pada pertemuan sebelumnya. Adapun yang akan kita pelajari hari ini terdiri dari:
1. Membuat matriks
2. Operasi matriks dengan bilangan skalar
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
## 2.2 Operasi Matriks dengan Bilangan Skalar
Operasi matriks dengan bilangan skalar adalah operasi matematika yang melibatkan matriks dengan bilangan skalar atau bilangan yang hanya memiliki nilai tunggal tanpa arah atau bukan vektor. Operasi matriks dengan bilangan skalar dilakukan dengan menerapkan operasi matematika pada setiap element matriks dengan bilangan skalar. Untuk melakukannya pada python dapat dilakukan langsung sebagai berikut:
```Python
print(f"perkalian   = \n{5 * np.array([[1,2,3],[4,5,6]])}\n")
print(f"penjumlahan = \n{5 + np.array([[1,2,3],[4,5,6]])}\n")
print(f"pengurangan = \n{5 - np.array([[1,2,3],[4,5,6]])}\n")
print(f"pembagian   = \n{5 / np.array([[1,2,3],[4,5,6]])}\n")
```
Output:
```
perkalian   = 
[[ 5 10 15]
 [20 25 30]]

penjumlahan = 
[[ 6  7  8]
 [ 9 10 11]]

pengurangan = 
[[ 4  3  2]
 [ 1  0 -1]]

pembagian   = 
[[5.         2.5        1.66666667]
 [1.25       1.         0.83333333]]
```
Dapat dilihat dari output di atas hasil dari operasi skalar adalah sebuah matriks dengan jumlah anggota yang sama dengan nilai tiap - tiap anggotanya telah dikenai operasi matematika dengan nilai skalar yang pada kasus di atas adalah `5`.
