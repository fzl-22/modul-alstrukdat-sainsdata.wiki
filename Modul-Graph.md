
## 1. Pengertian Graph

Graf adalah cara untuk menggambarkan hubungan antara objek-objek. Terdapat dua komponen utama dalam sebuah graf, yaitu simpul (vertices) yang merepresentasikan objek-objek tersebut, dan sisi (edges) yang merepresentasikan koneksi antara simpul-simpul tersebut.

Contoh sederhana untuk memahami konsep graf adalah dengan membayangkan sebuah jaringan sosial. Setiap orang dalam jaringan tersebut dapat direpresentasikan sebagai simpul, sedangkan hubungan antara mereka (misalnya pertemanan) dapat direpresentasikan sebagai sisi. Dengan graf, kita dapat melihat dan menganalisis hubungan antara orang-orang dalam jaringan tersebut.

![Graph](https://image.slidesharecdn.com/slideminggu3pertemuan1strukturdata1repariert-150917223955-lva1-app6891/95/slide-minggu-3-pertemuan-1-struktur-data1-repariert-30-638.jpg?cb=1442529654)

Graf memiliki berbagai aplikasi dalam berbagai bidang. Misalnya, dalam pemetaan, graf dapat digunakan untuk merepresentasikan jalan-jalan dan persimpangan dalam sebuah kota. Dalam transportasi, graf dapat digunakan untuk merepresentasikan jalur transportasi dan hubungan antara stasiun atau bandara. Dalam jaringan komputer, graf dapat digunakan untuk merepresentasikan hubungan antara perangkat dan rute komunikasi. Dalam rekayasa listrik, graf dapat digunakan untuk merepresentasikan jaringan kelistrikan dan aliran daya antara titik-titik dalam jaringan tersebut.

Perlu diingat bahwa istilah "graf" dalam konteks ini berbeda dengan grafik batang (bar charts) atau grafik fungsi (function plots), yang merupakan representasi visual dari data. Graf yang kita bahas di sini adalah representasi struktur hubungan antara objek-objek.

![Graph Berarah dan Tidak Berarah](https://3.bp.blogspot.com/-XJIzHRpZ7TI/Ws119714_sI/AAAAAAAAAfU/Q2WqxeUjFtYmAcTu4-M35aGFxYAR-eD2ACLcBGAs/s1600/Capture3.PNG)
Graf dapat divisualisasikan dengan menggunakan bentuk-bentuk geometris, seperti menggambar simpul-simpul sebagai oval atau persegi panjang, dan menggambar sisi-sisi sebagai segmen atau kurva yang menghubungkan simpul-simpul tersebut. Dalam representasi graf, sisi dapat memiliki arah atau tidak. Jika sisi memiliki arah, maka terdapat urutan khusus antara simpul-simpul yang terhubung. Namun, jika sisi tidak memiliki arah, maka urutan simpul-simpul tidak penting.

## 2. ADT Graph

Graf merupakan kumpulan dari simpul (vertices) dan sisi-sisi (edges). Abstraksi ini direpresentasikan melalui tiga tipe data utama: Vertex (simpul), Edge (sisi), dan Graph (graf).

- Vertex: Objek ringan yang menyimpan elemen sembarang yang diberikan oleh pengguna. Mendukung metode element() untuk mengambil elemen yang disimpan.
    
- Edge: Menyimpan objek terkait (misalnya, nomor penerbangan, jarak perjalanan, biaya). Dapat diambil menggunakan metode element(). Mendukung metode endpoints() yang mengembalikan tuple (u,v) yang menyatakan vertex u sebagai titik awal sisi dan vertex v sebagai tujuan. Metode opposite(v) mengembalikan ujung lainnya dari sisi yang memiliki vertex v sebagai salah satu ujungnya.

Graph memiliki metode-metode sebagai berikut:

| Metode                   | Deskripsi                                                                                                           |
|--------------------------|---------------------------------------------------------------------------------------------------------------------|
| vertex_count()           | Mengembalikan jumlah simpul dalam graf.                                                                             |
| vertices()               | Mengembalikan iterasi dari semua simpul dalam graf.                                                                 |
| edge_count()             | Mengembalikan jumlah sisi dalam graf.                                                                               |
| edges()                  | Mengembalikan iterasi dari semua sisi dalam graf.                                                                   |
| get_edge(u, v)           | Mengembalikan sisi dari simpul u ke simpul v, jika ada; jika tidak, mengembalikan None.                             |
| degree(v, out=True)      | Mengembalikan jumlah sisi yang terhubung dengan simpul v pada graf tak berarah.                                     |
| incident_edges(v, out=True) | Mengembalikan iterasi dari semua sisi yang terhubung dengan simpul v.                                                 |
| insert_vertex(x=None)    | Membuat dan mengembalikan simpul Vertex baru yang menyimpan elemen x.                                               |
| insert_edge(u, v, x=None)| Membuat dan mengembalikan sisi Edge baru dari simpul u ke simpul v, yang menyimpan elemen x (None secara default).  |
| remove_vertex(v)         | Menghapus simpul v beserta semua sisi yang terhubung dengannya dari graf.                                            |
| remove_edge(e)           | Menghapus sisi e dari graf.                                                                                         |

## 3. Struktur Data untuk Grafik

Dalam representasi graf, terdapat empat struktur data yang umum digunakan.

1. Daftar Sisi (edge list): Struktur data ini menggunakan daftar tanpa urutan untuk menyimpan semua sisi graf. Namun, pencarian sisi tertentu atau himpunan sisi terhubung dengan simpul tertentu tidak efisien dalam struktur ini.
    
2. Daftar Ketetanggaan (adjacency list): Struktur data ini menyimpan daftar terpisah untuk setiap simpul, yang berisi sisi-sisi terhubung dengan simpul tersebut. Dengan menggunakan struktur ini, kita dapat dengan mudah menemukan semua sisi terhubung dengan sebuah simpul.
    
3. Peta Ketetanggaan (adjacency map): Mirip dengan daftar ketetanggaan, namun wadah untuk sisi-sisi terhubung dengan simpul diorganisir sebagai peta. Dengan menggunakan peta ini, kita dapat dengan cepat mengakses sisi tertentu berdasarkan pasangan simpul.
    
4. Matriks Ketetanggaan (adjacency matrix): Struktur data ini menggunakan matriks n × n, di mana setiap entri mewakili sisi antara pasangan simpul tertentu. Keuntungan dari matriks ini adalah akses ke sisi tertentu sangat cepat, tetapi membutuhkan ruang yang lebih besar untuk graf yang besar.

## 3. Implementasi Graph

```python
class Vertex:
    """Lightweight vertex structure for a graph."""
    __slots__ = '_element'

    def __init__(self, x):
        """Do not call constructor directly. Use Graph's insert_vertex(x)."""
        self._element = x

    def element(self):
        """Return element associated with this vertex."""
        return self._element

    def __hash__(self):
        # Allow vertex to be a map/set key
        return hash(id(self))

    # ------------------------- nested Edge class -------------------------
    class Edge:
        """Lightweight edge structure for a graph."""
        __slots__ = '_origin', '_destination', '_element'

        def __init__(self, u, v, x):
            """Do not call constructor directly. Use Graph's insert_edge(u, v, x)."""
            self._origin = u
            self._destination = v
            self._element = x

        def endpoints(self):
            """Return (u, v) tuple for vertices u and v."""
            return (self._origin, self._destination)

        def opposite(self, v):
            """Return the vertex that is opposite v on this edge."""
            return self._destination if v is self._origin else self._origin

        def element(self):
            """Return element associated with this edge."""
            return self._element

        def __hash__(self):
            # Allow edge to be a map/set key
            return hash((self._origin, self._destination))

```

Bagian 1: **Konstruktor dan Properti Dasar Graf**

```python
class Graph:
    def __init__(self, directed=False):
        self.outgoing = {}
        self.incoming = {} if directed else self.outgoing
```
Di sini, kita memiliki konstruktor kelas `Graph`. Ketika kita membuat objek `Graph`, kita dapat menentukan apakah graf tersebut bersifat directed (berarah) atau undirected (tidak berarah). Konstruktor ini akan menciptakan dua adjacency map: `outgoing` dan `incoming`. `outgoing` digunakan untuk menyimpan daftar adjacent vertices untuk setiap vertex dalam graf. Pada graf directed, `incoming` akan menjadi alias dari `outgoing`, sehingga setiap edge akan berjalan satu arah. Namun, jika graf undirected, `incoming` akan menjadi identik dengan `outgoing`, sehingga setiap edge akan dianggap dua arah.

Properti `outgoing` dan `incoming` digunakan untuk menyimpan struktur data adjacency map.

Bagian 2: **Pengambilan Informasi Graf**

```python
    def is_directed(self):
        return self.incoming is not self.outgoing

    def vertex_count(self):
        return len(self.outgoing)

    def vertices(self):
        return self.outgoing.keys()

    def edge_count(self):
        total = sum(len(self.outgoing[v]) for v in self.outgoing)
        return total if self.is_directed() else total // 2

    def edges(self):
        result = set()
        for secondary_map in self.outgoing.values():
            result.update(secondary_map.values())
        return result

```
Kode di atas adalah metode-metode yang digunakan untuk mendapatkan informasi tentang graf:

- `is_directed()`: Metode ini mengembalikan `True` jika graf bersifat directed (berarah), dan `False` jika graf bersifat undirected (tidak berarah).
    
- `vertex_count()`: Metode ini mengembalikan jumlah total vertices dalam graf.
    
- `vertices()`: Metode ini mengembalikan iterator dari semua vertices dalam graf.
    
- `edge_count()`: Metode ini mengembalikan jumlah total edges dalam graf. Pada graf undirected, edges akan dihitung sebagai satu, sedangkan pada graf directed, edges akan dihitung secara keseluruhan (baik arah maju maupun arah mundur).
    
- `edges()`: Metode ini mengembalikan himpunan (set) dari semua edges dalam graf. Metode ini menghindari penggandaan tepi (edges) pada graf undirected.

Bagian 3: **Operasi pada Graf**

```python
    def get_edge(self, u, v):
        return self.outgoing[u].get(v)

    def degree(self, v, outgoing=True):
        adj = self.outgoing if outgoing else self.incoming
        return len(adj[v])

    def incident_edges(self, v, outgoing=True):
        adj = self.outgoing if outgoing else self.incoming
        for edge in adj[v].values():
            yield edge

    def insert_vertex(self, x=None):
        v = self.Vertex(x)
        self.outgoing[v] = {}
        if self.is_directed():
            self.incoming[v] = {}
        return v

    def insert_edge(self, u, v, x=None):
        e = self.Edge(u, v, x)
        self.outgoing[u][v] = e
        self.incoming[v][u] = e

```

Kode di atas adalah berbagai operasi yang dapat dilakukan pada graf:

- `get_edge(u, v)`: Metode ini mengembalikan tepi (edge) dari vertex `u` ke vertex `v`, atau `None` jika vertex `u` dan `v` tidak berdekatan.
    
- `degree(v, outgoing=True)`: Metode ini mengembalikan jumlah tepi (edges) yang berhubungan dengan vertex `v` dalam graf. Jika parameter `outgoing` diset sebagai `True` (default), maka akan menghitung jumlah outgoing edges (edges yang berawal dari `v`). Jika parameter `outgoing` diset sebagai `False`, maka akan menghitung jumlah incoming edges (edges yang berakhir di `v` pada graf directed).
    
- `incident_edges(v, outgoing=True)`: Metode ini mengembalikan generator yang menghasilkan semua tepi (edges) yang berhubungan dengan vertex `v` dalam graf. Jika parameter `outgoing` diset sebagai `True` (default), maka akan menghasilkan outgoing edges (edges yang berawal dari `v`). Jika parameter `outgoing` diset sebagai `False`, maka akan menghasilkan incoming edges (edges yang berakhir di `v` pada graf directed).
    
- `insert_vertex(x=None)`: Metode ini menyisipkan vertex baru ke dalam graf dengan elemen `x`. Metode ini akan mengembalikan vertex yang baru dibuat.
    
- `insert_edge(u, v, x=None)`: Metode ini menyisipkan tepi (edge) baru dari vertex `u` ke vertex `v` dengan elemen tambahan `x`. Tepi ini akan berjalan dari `u` ke `v` pada graf directed, dan juga dari `v` ke `u` pada graf undirected.


## 4. Traversal Graph

## Pengertian Traversal Graph

Traversal Graph (traversal graf) adalah proses melintasi atau mengunjungi semua simpul (vertices) dalam sebuah graf. Traversal digunakan untuk mengakses, memeriksa, atau memanipulasi setiap simpul dalam graf secara sistematis, sehingga tidak ada simpul yang terlewat. Proses traversal digunakan dalam berbagai algoritma graf, seperti pencarian jalur, penemuan komponen terhubung, atau analisis struktur graf.

## Implementasi

```python
class GraphTraversal:
    def __init__(self, graph):
        self.graph = graph
        self.visited = {}

    def traverse_dfs(self, start_vertex):
        self._reset_visited()
        self._traverse_dfs_recursive(start_vertex)

    def _traverse_dfs_recursive(self, vertex):
        self.visited[vertex] = True
        print("Visiting vertex:", vertex)
        
        for neighbor in self.graph.outgoing[vertex]:
            if neighbor not in self.visited:
                self._traverse_dfs_recursive(neighbor)

    def _reset_visited(self):
        self.visited = {}

```

Penjelasan singkat mengenai implementasi di atas:

- `GraphTraversal` adalah kelas yang bertanggung jawab untuk melakukan traversal pada graf.
- Pada konstruktor `__init__`, kita menyimpan referensi ke graf yang akan dilintasi dan inisialisasi `self.visited` sebagai kamus kosong yang akan digunakan untuk melacak simpul mana yang sudah dikunjungi.
- Metode `traverse_dfs(start_vertex)` adalah metode publik yang digunakan untuk memulai proses _depth-first search_ (DFS) dari simpul `start_vertex`.
- Metode `_traverse_dfs_recursive(vertex)` adalah metode rekursif internal yang melakukan DFS pada graf. Metode ini akan mengunjungi simpul `vertex`, mencetaknya, dan kemudian secara rekursif melanjutkan proses DFS ke tetangga-tetangganya yang belum dikunjungi.
- Metode `_reset_visited()` digunakan untuk mengatur ulang kamus `self.visited` sehingga semua simpul dianggap belum dikunjungi sebelum proses traversal dimulai.

Penggunaan Traversal Graph:

```python

# Membuat objek graph
graph = Graph()

# Menambahkan simpul-simpul ke dalam graph

# Membuat objek GraphTraversal
traversal = GraphTraversal(graph)

# Melakukan traversal DFS dari simpul awal
traversal.traverse_dfs(start_vertex)

```