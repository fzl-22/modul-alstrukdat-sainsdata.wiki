# 1. Algoritma Searching
Dalam dunia pemrograman terdapat sebuah permasalahan yang sering ditemui yaitu permasalahan pencarian data. Untuk menyelesaikan permasalahan tersebut maka dibuatlah **Searching Algorithm** yaitu algoritma yang digunakan untuk mencari satu atau banyak data di antara sekelompok data. 

Pada python sendiri terdapat operator yang dapat digunakan untuk mencari data pada suatu list yaitu operator `in` yang mana penerapannya adalah sebagai berikut:
```Python
angka = [1,2,3,4,5]
print(1 in angka)
```
Output:
```
True
```
Pada cara di atas, kita telah dipermudah untuk mencari data dengan menggunakan `in` operator. Di belakang in operator terdapat sebuah algoritma yang berjalan untuk mencari data yang diinginkan. 

Terkadang kita membutuhkan suatu metode pencarian yang lebih cepat dari `in` operator. Untuk menjawab kebutuhan tersebut maka terdapat beberapa jenis **Searching Algorithm** yang dapat digunakan. Pada pembahasan kali ini jenis dari **Searching Algorithm** yang akan dibahas adalah **Linear Search** dan **Binary Search** 
## 1.1 Linear Search
**Linear Search** merupakan sebuah algoritma pencarian yang melakukan pencarian dengan melakukan pencocokan setiap element dari awal hingga ditemukan element yang dicari. Jika kita ilustrasikan sebuah buku maka dan data adalah halaman yang ingin kita cari, maka **Linear Searching** adalah metode untuk menemukan halaman tersebut dengan membuka satu persatu halaman buku tersebut. Berikut merupakan ilustrasi dari berjalannya **Linear Searching**.

![](https://codehs.com/uploads/368f16bf40f08555bf0ed9fd7e49084c)

Pada ilustrasi di atas Linear Searching akan melakukan pencarian pada setiap data pada baris data dari awal hingga akhir. Dengan metode seperti itu maka Linear Searching setidaknya membutuhkan N langkah untuk case terburuk dan 1 langkah untuk case terbaik. 

Adapun untuk implementasi kode pemograman dari **Linear Searching** adalah sebagai berikut:
```Python
angka = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

cari = int(input())
ketemu = -1
for i in angka:
    if (i == cari):
        ketemu = 1

if (ketemu == 1):
    print("ketemu")
else:
    print("gak ketemu")
```
## 1.2 Binary Search
## 1.3 Jump Search
## 1.4 Interpolation Search
## Fibonacchi Search


