# 1. Definisi Tree

# 2. Membuat Tree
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