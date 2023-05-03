# 1. Array

Array merupakan sebuah struktur data yang digunakan untuk menyimpan kumpulan data dengan tipe yang sama, yang disusun secara berurutan dalam satu variabel tunggal.

`````Python
import numpy as np # import modul numpy dengan alias sebagai np
`````

Apabila modul NumPy tidak ada, install terlebih dahulu di Anaconda Prompt atau terminal dengan mengetikkan:

`````Python
conda install numpy
`````

Walaupun serupa, tentu saja terdapat perbedaan antara Array dan List, yaitu

1. `array` bersifat *homogen* (hanya dapat menyimpan elemen-elemen dengan tipe data yang sama). Sedangkan, `list` bersifat *heterogen* (dapat menyimpan elemen-elemen dengan tipe data yang berbeda).
2. Banyak elemen dalam array bersifat *statis* (tetap). Sedangkan, banyak elemen dalam  `list` bersifat dinamis (dapat diubah-ubah).
3. `array` jauh lebih cepat dan hemat memory daripada `list`. Hal ini dikarenakan modul `numpy` dibangun di atas bahasa C yangmana jauh lebih cepat daripada Python (nanti kita akan buktikan). Alasan lainnya adalah karena elemen-elemen `array` tersimpan dalam memory yang terletak bersebelahan dan bertipe data sama, sehingga lebih cepat dan mudah diakses.
4. `array` memiliki banyak sekali method/fungsi untuk komputasi numerik. Sedangkan, `list` tidak punya. Sebagai informasi, NumPy memiliki kepanjangan 'Numerical Python', yangmana memang secara khusus digunakan untuk memfasilitasi komputasi-komputasi numerik.

Array multidimensi adalah struktur data yang terdiri dari dua atau lebih dimensi, yang dapat digunakan untuk menyimpan sekelompok nilai terkait. Array multidimensi sangat berguna dalam pemrograman, terutama dalam konteks matematika atau ilmu komputer. Misalnya, array dua dimensi dapat digunakan untuk merepresentasikan matriks atau tabel, sedangkan array tiga dimensi dapat digunakan untuk merepresentasikan kubus atau volume.

## 1.1 Deklarasi Array

Karena bersifat statis dan homogen, maka ukuran dan tipe data dari sebuah `array` harus ditentukan sejak awal dan tidak bisa diubah-ubah lagi. Berikut adalah beberapa cara yang umum untuk mendeklarasikan sebauh `array`.

### 1.1.1 numpy.array

Deklarasi menggunakan `numpy.array` sering digunakan untuk mendeklarasikan array dan sekaligus menginisialisasi nilainya secara manual. 

`````Python
arr = np.array(<iterable>, <datatype>)
`````

Parameter pertama, yaitu `iterable` artinya adalah data apapun yang bisa diiterasikan, contohnya `list` dan `tuple` yang akan menjadi data-data yang disimpan di dalam `array`. Sedangkan, parameter keduanya adalah tipe data dari semua elemen yang disimpan tersebut. Apabila tipe data tidak disebutkan, maka secara default akan menjadi `int`.

`````Python
arrFloat = np.array([1, 4, 3, 20, 11], float) # array dengan tipe data integer
arrStr = np.array(['Cristiano', 'Mbappe', 'Modric', 'Griezmann'])
arr2D = np.array([[1, 2, 3],
		  [4, 5, 6],
		  [7, 8, 9]])

print(arrFloat)
print(arrStr)
print(arr2D)
`````

Apabila ingin membuat array multidimensi secara manual, maka penulisan tanda kurung siku '\[' dan '\]' perlu diperhatikan. Perhatikan konsep berikut:

- Array 1 dimensi terdiri dari beberapa elemen data.
- Array 2 dimensi terdiri dari beberapa array 1 dimensi.
- Array 3 dimensi terdiri dari beberapa array 2 dimensi.
- Array N dimensi terdiri dari beberapa array N - 1 dimensi.

Maka dari itu, tanda kurung siku dalam `np.array( )` digunakan untuk mengapit dimensi di bawahnya.

```
Array 1 Dimensi:
[1, 2, 3, 4, 5] <- tanda [ ] mengapit elemen-elemen data array

Array 2 Dimensi
[ <- mengapit beberapa array 1 dimensi 
	[1, 2, 3], <- mengapit elemen-elemen dalam array 1 dimensi pertama
	[4, 5, 6], <- mengapit elemen-elemen dalam array 1 dimensi kedua
	[7, 8, 9]  <- mengapit elemen-elemen dalam array 1 dimensi ketiga
] <- mengapit beberapa array 1 dimensi

Array 3 Dimensi
[ <- mengapit beberapa array 2 dimensi
	[  <- mengapit beberapa array 1 dimensi dalam array 2 dimensi pertama
		[1, 2, 3], <- mengapit elemen-elemen dalam array 1 dimensi pertama
		[4, 5, 6], <- mengapit elemen-elemen dalam array 1 dimensi kedua
		[7, 8, 9]  <- mengapit elemen-elemen dalam array 1 dimensi ketiga
	], <- mengapit beberapa array 1 dimensi dalam array 2 dimensi pertama
	[  <- mengapit beberapa array 1 dimensi dalam array 2 dimensi kedua
		[10, 11, 12], <- mengapit elemen-elemen dalam array 1 dimensi keempat
		[13, 14, 15], <- mengapit elemen-elemen dalam array 1 dimensi kelima
		[16, 17, 18]  <- mengapit elemen-elemen dalam array 1 dimensi keenam
	] <- mengapit beberapa array 1 dimensi dalam array 2 dimensi kedua
] <- mengapit beberapa array 2 dimensi
```


### 1.1.2 numpy.arange dan numpy.linspace

Terkadang, ternyata kita membutuhkan ingin menginisiasi nilai array yang memiliki 'pola' dan otomatis dijalankan. Di sinilah `np.arange` dan `np.linspace` beraksi.

**> np.arange**
Method `np.arange` digunakan untuk mendeklarasikan dan menginisialisasi nilai array dengan nilai yang memiliki jarak yang sama dalam interval tertentu. Berikut adalah format penulisannya:

`````Python
arrArange = np.arange(<start>, <stop>, <step>, <dtype>)

# start memiliki nilai default 0
# stop wajib dituliskan
# step memiliki nilai default 1
# dtype memiliki nilai default int
`````

Sebagai contoh, 

`````Python
arrArange1 = np.arange(2, 12, 3)
arrArange2 = np.arange(1, 10, 2, float)

print(arrArange1)
print(arrArange2)
`````

**> np.linspace**
Method ini mirip dengan `np.arange`, namun perbedaannya ada di parameter step-nya. Apabila step pada `np.arange` dideklarasikan secara manual, maka step pada `np.linspace` dibuat secara otomatis berdasarkan 'banyak data yang diinginkan' dari start hingga stop. Semakin banyak data yang diinginkan, maka semakin kecil pula stepnya dan sebaliknya. Perhatikan format berikut:

`````Python
arrLins = np.linspace(<start>, <stop>, <num>, <retstep>, <dtype>)

# start wajib dituliskan
# stop wajib dituliskan
# num memiliki nilai default 50
# retstep memiliki nilai default False
# dtype memiliki nilai default float
`````

Seringkali parameter yang digunakan hanyalah 3 parameter pertama (start, stop, dan num). Sebagai contoh, `np.linspace(0, 5, 5)` akan menginisialisasikan sebanyak 5 data yang berjarak sama dari 0 hingga 5 (yaitu 0.0, 1.25, 2.5, 3.75, 5.0). Parameter retstep (apabila True) akan me-return-kan tidak hanya array-nya, namun juga step dari nilai-nilai dalam array tersebut, yaitu 0.0, 1.25, 2.5, 3.75, 5.0 dan 1.25 sebagai step-nya. Contoh outputnya adalah sebagai berikut:

`````Python
arrLins2 = np.linspace(2, 3, 5)
arrLins3 = np.linspace(2, 3, 5, dtype=int)
arrLins4 = np.linspace(2, 3, 5, retstep=True)

print(arrLins2) # Output: [2.   2.25 2.5  2.75 3.  ]
print(arrLins3) # Output: [2 2 2 2 3]
print(arrLins4) # Output: (array([2.  , 2.25, 2.5 , 2.75, 3.  ]), 0.25)
`````

### 1.1.3 numpy.zeros dan numpy.ones

Method `np.zeros` akan menginisialisasikan nilai 0 pada kesuluruhan elemen array dengan ukuran tertentu, sedangkan `np.ones` akan menginisialisasikan nilai 1 dengan cara yang sama. Berikut adalah format syntaxnya:

`````Python
arrZero = np.zeros(<shape>, <dtype>)

# shape wajib dituliskan
# dtype memiliki nilai default float
`````

Parameter `shape` mewakili ukuran array yang dibuat, misalnya `np.zeros(9)` akan membuat array `zeros` berukuran 9. Sedangkan, `np.zeros((3, 4))` akan membuat array multidimensi dengan ukuran 3 $\times$ 4, dan seterusnya (array multidimensi akan dibahas pada pertemuan selanjutnya). Berikut adalah contohnya:

`````Python
arrZero1 = np.zeros(5)
arrZero2 = np.zeros(5, dtype=int)
arrZero3 = np.zeros((3, 4))
arrZero4 = np.zeros((3, 4, 5), dtype=int)

print(arrZero1) # Output: [0. 0. 0. 0. 0.]
print(arrZero2) # Output: [0 0 0 0 0]
print(arrZero3)
# Output:
# [[0. 0. 0. 0.]
#  [0. 0. 0. 0.]
#  [0. 0. 0. 0.]]

print(arrZero4)
# Output:
# [[[0 0 0 0 0]
#   [0 0 0 0 0]
#   [0 0 0 0 0]
#   [0 0 0 0 0]]
# 
#  [[0 0 0 0 0]
#   [0 0 0 0 0]
#   [0 0 0 0 0]
#   [0 0 0 0 0]]
#
#  [[0 0 0 0 0]
#   [0 0 0 0 0]
#   [0 0 0 0 0]
#   [0 0 0 0 0]]]
`````

Method `np.ones` juga digunakan dengan cara yang sama, hanya berbeda nama method dan nilai yang diinisialisasikan ke dalam array (yaitu 1).

### 1.1.4 numpy.empty

Kedua method di atas tidaklah kosong mengingat setiap elemen dalam array memiliki nilai 0 atau 1. Apabila kita ingin mendeklarasikan array yang 'kosong' (walaupun tidaklah kosong secara literal), maka gunakan `np.empty` yangmana memiliki format berikut:

`````Python
arrEmpty = np.empty(<shape>, <dtype>)

# shape wajib dituliskan
# dtype memiliki nilai default float
`````

Contoh:
`````Python
arrEmpty1 = np.empty(5, int)
arrEmpty2 = np.empty((3, 4))

print(arrEmpty1) # Apakah arraynya memiliki isi?
print(arrEmpty2) # Apakah arraynya memiliki isi?

for i in range(len(arrEmpty1)):
	arrEmpty1[i] = int(input()) 

for i in range(len(arrEmpty2)):
	for j in range(len(arrEmpty2[i])):
		arrEmpty2[i][j] = float(input())
`````

Hal yang menarik adalah bahwa walaupun namanya `np.empty`, tetapi arraynya tidaklah kosong, seperti pada output di laptop saya (output di laptop kalian kemungkinan besar berbeda).

[[https://github.com/fzl-22/ALPRO-SainsData-ITTelkomSurabaya/blob/master/images/np.empty.png]]

Maksud dari `empty` bukanlah array yang benar-benar kosong tanpa nilai, karena isinya akan otomatis terisi dengan data sampah di memory.  `empty` yang dimaksud adalah 'kosong' dari nilai hasil inisialisasi dari user. Cara deklarasi menggunakan `np.empty` adalah 'good practice' karena lebih cepat dari `np.zeros` dan `np.ones`. 

## 1.2 Method dan Fungsi pada NumPy

Keunggulan dari NumPy adalah memiliki banyak atribut dan method sendiri (bukan Built-In Python) yang lebih cepat komputasinya dan siap digunakan. Berikut adalah beberapa contoh yang umum digunakan:

`````Python
arr1 = np.array([10, 21, 19, 23, 46, 80, -1, 0, 13])
arr2 = np.array([1, 30, 8, 7, 9, 12, 77, -92, 11])

# Atribut
arr1.ndim # Untuk mengetahui N dimensi dari array
arr1.shape # Untuk mengetahui ukuran array
arr1.size # Untuk mengetahui banyaknya data dalam array
arr1.dtype # Untuk mengetahui tipe data elemen array

# Method
arr1.min() # Mencari nilai minimum dari elemen-elemen pada array
arr1.max() # Mencari nilai maximum dari alemen-elemen pada array
arr1.mean() # Mencari rata-rata dari elemen-elemen pada array
arr1.std() # Mencari standar deviasi dari elemen-elemen pada array
arr1.var() # Mencari varian dari elemen-elemen pada array

# Fungsi (secara element-wise)
result = np.add(arr1, arr2) # array baru dari hasil penjumlahan setiap elemen yang berkorespondensi dari beberapa array
result = np.substract(arr1, arr2) # array baru dari hasil pegurangan setiap elemen yang berkorespondensi dari beberapa array
result = np.multiply(arr1, arr2) # array baru dari hasil perkalian setiap elemen yang berkorespondensi dari beberapa array
result = np.divide(arr1, arr2) # array baru dari hasil pembagian setiap elemen yang berkorespondensi dari beberapa array
result = np.mod(arr1, arr2) # array baru dari hasil modulo setiap elemen yang berkorespondensi dari beberapa array
`````

Note: Fungsi-fungsi di atas juga berlaku untuk array multidimensi.

## 1.3 Cara Mengakses Elemen pada Array

### 1.3.1 Mengakses elemen berdasarkan indeks:

Mengakses elemen pada array berdasarkan indeks berarti mengambil nilai atau data pada posisi atau indeks tertentu dalam array. Indeks pada array dimulai dari 0 dan cara mengaksesnya menggunakan tanda kurung siku [] dengan menuliskan indeks elemen yang ingin diambil.
``````Python
# membuat array multidimensi
matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]

print(matrix[1][2])
print(matrix[2][2])
print(matrix[0][1])
``````

### 1.3.2 Mengakses menggunakan looping

Array dapat diakses dengan looping untuk mengakses setiap elemennya atau menggunakan looping dengan range untuk mengakses elemen dalam array berdasarkan indeksnya.
``````Python
array = [[1,2,3], [4,5,6], [7,8,9]]

# Mengakses elemen array dengan perulangan for
for row in array:
    for col in row:
        print(col)

# Mengakses elemen array berdasarkan indeks dengan perulangan for dan range
for i in range(len(array)):
    for j in range(len(array[i])):
        print(array[i][j])

``````

