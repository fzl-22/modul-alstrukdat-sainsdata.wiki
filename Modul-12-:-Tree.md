# 1. Definisi Tree
Seperti yang pernah dijelaskan pada pertemuan awal bahwa data struktur terbagi menjadi 2 yaitu linear dan non-linear data structure. Selain disebut non-linear data structure, data structure tersebut juga sering disebut dengan hierarki data structure. Hal tersebut dikarenakan dalam penyusunannya, data di dalam struktur data ini seakan memiliki tingkatan/hirarki yang saling berelasi satu sama lain. Selain memiliki tingkatan penyusunan struktur data tree jika divisualisasikan mirip dengan pohon yang dibalik. Agar lebih jelas perhatikan visualisasi berikut:

![](https://miro.medium.com/v2/resize:fit:1015/0*PZLEPHbPoQVWpEXi)

Dalam tree data atau element disebut dengan node dengan node paling atas/awal disebut dengan root yaitu node asal dari semua node di bawahnya. Kemudian jika sebuah node memiliki cabang (edge) yang berujung pada node lain maka node lain/turunannya tersebut disebut dengan children dan node asal cabang atau yang memiliki edge disebut dengan parent. Namun jika sebuah node tidak memiliki cabang lagi maka node tersebut disebut dengan leaf node.

Dapat dilihat juga terdapat level level pada setiap baris node. Level - level tersebut yang disebut dengan hirarki pada struktur data tree.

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
