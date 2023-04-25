# 1. Definisi Tree
Seperti yang pernah dijelaskan pada pertemuan awal bahwa data struktur terbagi menjadi 2 yaitu linear dan non-linear data structure. Selain disebut non-linear data structure, data structure tersebut juga sering disebut dengan hierarki data structure. Hal tersebut dikarenakan dalam penyusunannya, data di dalam struktur data ini seakan memiliki tingkatan/hirarki yang saling berelasi satu sama lain. Selain memiliki tingkatan penyusunan struktur data tree jika divisualisasikan mirip dengan pohon yang dibalik. Agar lebih jelas perhatikan visualisasi berikut:

![](https://miro.medium.com/v2/resize:fit:1015/0*PZLEPHbPoQVWpEXi)

Dalam tree data atau element disebut dengan node dengan node paling atas/awal disebut dengan root yaitu node asal dari semua node di bawahnya. Kemudian jika sebuah node memiliki cabang (edge) yang berujung pada node lain maka node lain/turunannya tersebut disebut dengan children dan node asal cabang atau yang memiliki edge disebut dengan parent. Namun jika sebuah node tidak memiliki cabang lagi maka node tersebut disebut dengan leaf node. Selain istilah tadi juga terdapat 2 istilah lagi yaitu `ancestor` dan `descendant`

Dapat dilihat juga terdapat level level pada setiap baris node. Level - level tersebut yang disebut dengan hirarki pada struktur data tree.

Berikut ini adalah daftar beberapa terminologi yang terkait dengan struktur data tree:

1. Root: Node teratas dalam struktur tree yang tidak memiliki parent atau induk node.

2. Parent: Node yang memiliki satu atau lebih anak atau turunan.

3. Child: Node yang merupakan turunan atau anak dari parent node.

4. Sibling: Node yang berada pada level yang sama dalam struktur tree, dan memiliki parent node yang sama.

5. Leaf: Node yang tidak memiliki anak atau turunan.

6. Depth: Jarak dari root node ke suatu node dalam tree, dihitung dengan jumlah edge yang dilalui.

7. Height: Jarak terpanjang dari suatu node ke leaf node di bawahnya, dihitung dengan jumlah edge yang dilalui.

8. Level: Jumlah edge yang dilalui dari root node ke suatu node, dihitung mulai dari 0 (untuk root node).

9. Ancestor: Node yang berada pada jalur dari root node ke suatu node, termasuk parent node dari node tersebut.

10. Descendant: Node yang berada pada jalur dari suatu node ke leaf node di bawahnya, termasuk child node dari node tersebut.

11. Subtree: Tree yang terbentuk dari suatu node dan semua descendant node-nya.

12. Binary tree: Tree yang setiap node-nya memiliki paling banyak dua anak atau turunan.

13. Balanced tree: Tree yang setiap cabang atau branch-nya memiliki ketinggian yang seimbang, sehingga pencarian, penambahan, dan penghapusan data dapat dilakukan dengan efisien.

14. Complete binary tree: Binary tree yang seluruh leaf node-nya terdapat pada level yang sama, dan seluruh parent node-nya memiliki dua anak atau turunan (kecuali mungkin pada level terakhir).

15. Binary search tree: Binary tree yang setiap node-nya memenuhi sifat bahwa nilai pada anak kiri lebih kecil daripada nilainya, dan nilai pada anak kanan lebih besar daripada nilainya.

Itu adalah beberapa terminologi umum dalam struktur data tree, tentunya masih banyak lagi istilah-istilah lain yang terkait dengan struktur data tree.

## 1.2 Kenapa Tree?

# 2. Membuat Tree
Pada pertemuan kali ini kita akan mengimplementasikan tree menggunakan pendekatan class. Namun, jika kalian sudah melihat kode program di bawah dan merasa kebingungan maka perhatikan penjelasan singkat berikut ini. Kode program rumit di bawah sebenarnya mengusung konsep nested list atau list di dalam list. Jika kita sederhanakan kode program di bawah maka akan menjadi seperti berikut:
```Python
# ROOT NODE
Elektronik = []

# NODE CHILDREN
Laptop = ["Windows", "Linux", "Mac"]
Smartphone = ["Samsung", "Xiaomi", "Realme"]
TV = ["LG", "Thosiba"]

# ADD EDGE
Elektronik.append(Laptop)
Elektronik.append(Smartphone)
Elektronik.append(TV)
```
Kode di atas adalah ilustrasi sederhana dari cara menyusun dan menambahkan node pada struktur data tree. Namun berbeda dengan kode di atas yang node hanya berupa list, pada implementasi di bawah node adalah sebuah object yang menyimpan/menghubungkan childrennya melalui atribute children dengan tipe data list.

```Python
class TreeNode:
    def __init__(self, data):
        self.data = data
        self.children = []
        self.parent = None

    def add_child(self, child):
        child.parent = self
        self.children.append(child)

    def print_tree(self):
        level = self.get_level()
        space = ''
        if (level > 0):
            space = " " * level + "|" + "_" * self.get_level()
        print(space + self.data)
        if len(self.children) > 0:
            for child in self.children:
                child.print_tree()

    def get_level(self):
        level = 0
        p = self.parent
        while p:
            level += 1
            p = p.parent
        return level

def build_node():
    root = TreeNode("Elektronik")

    # Laptop Tree
    laptop = TreeNode("Laptop")
    laptop.add_child(TreeNode("Windows"))
    laptop.add_child(TreeNode("Linux"))
    laptop.add_child(TreeNode("Mac"))

    # Smartphone
    smartphone = TreeNode("Smartphone")
    smartphone.add_child(TreeNode("Samsung"))
    smartphone.add_child(TreeNode("Xiaomi"))
    smartphone.add_child(TreeNode("Realme"))

    # TV
    TV = TreeNode("TV")
    TV.add_child(TreeNode("LG"))
    TV.add_child(TreeNode("Thosiba"))

    # Root
    root.add_child(laptop)
    root.add_child(smartphone)
    root.add_child(TV)

    return root

tree = build_node()
tree.print_tree()
```
Output:
```
Elektronik
 |_Laptop
  |__Windows
  |__Linux
  |__Mac
 |_Smartphone
  |__Samsung
  |__Xiaomi
  |__Realme
 |_TV
  |__LG
  |__Thosiba
```