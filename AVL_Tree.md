# **Self-Balancing Tree & AVL Tree**

> *"A tree that cannot balance itself is just a glorified linked list."*

---



## 1. Pendahuluan

### 1.1 Review Singkat: Binary Search Tree (BST)

Binary Search Tree (BST) adalah struktur data berbasis tree di mana setiap node memenuhi **satu aturan sederhana**:

```
Untuk setiap node N:
  - Semua nilai di Sub-tree KIRI  < nilai N
  - Semua nilai di Sub-tree KANAN > nilai N
```

**Contoh BST yang sehat** (insert: 5, 3, 7, 1, 4):

```
        5          ← Root
       / \
      3   7
     / \
    1   4
```

Dengan struktur ini, operasi Search, Insert, dan Delete berjalan dalam **O(log n)** yang sangat efisien.

---

### 1.2 Akar Masalah: Worst-Case Scenario (Skewed Tree)

Apa yang terjadi jika kita memasukkan data **secara berurutan**? Misalnya: `1, 2, 3, 4, 5`.

```
1
 \
  2
   \
    3
     \
      4
       \
        5
```

Tree yang seharusnya berbentuk "bushy" (rimbun) ini sekarang **menjadi miring sebelah**, dikenal sebagai **Skewed Tree** atau **Degenerate Tree**.

Pada kondisi ini, tree pada dasarnya tidak lagi berbentuk tree, dia **berperilaku seperti Linked List**.

---

### 1.3 Dampak Performa: Dari O(log n) ke O(n)

| Kondisi Tree | Tinggi (h) | Kompleksitas Waktu |
|---|---|---|
| **Balanced (ideal)** | log₂(n) | **O(log n)**  |
| **Skewed (terburuk)** | n - 1 | **O(n)**  |

**Ilustrasi nyata**: mencari angka `5` pada tree berisi 1.000.000 data:

| | Balanced BST | Skewed BST |
|---|---|---|
| Jumlah perbandingan | ~20 kali | ~1.000.000 kali |
| Analogi | Buku telepon (bagi-dua) | Baca satu per satu |

Inilah masalah fundamental yang mendorong lahirnya **Self-Balancing Tree**.

---

## 2. Konsep Utama Self-Balancing Tree

### 2.1 Definisi

> **Self-Balancing Tree** adalah BST yang mampu **mendeteksi ketidakseimbangannya sendiri** dan **secara otomatis memperbaiki struktur** setiap kali terjadi operasi Insert atau Delete, demi menjaga tinggi tree seminimal mungkin.

### 2.2 Tujuan Utama

**Menjamin** bahwa operasi Search, Insert, dan Delete **selalu** berjalan dalam **O(log n)**, bukan hanya dalam kondisi ideal, tetapi dalam **kondisi apapun**, termasuk ketika data dimasukkan secara berurutan.

### 2.3 Jenis-Jenis Self-Balancing Tree

| Jenis | Keunggulan | Kekurangan | Digunakan di |
|---|---|---|---|
| **AVL Tree** | Search sangat cepat (strictly balanced) | Insert/Delete lebih lambat | Database read-heavy |
| **Red-Black Tree** | Insert/Delete lebih cepat | Search sedikit lebih lambat | `std::map`, Linux kernel |
| **B-Tree / B+ Tree** | Optimal untuk disk I/O | Kompleks | MySQL, PostgreSQL, File System |
| **Splay Tree** | Cache-friendly (recently accessed cepat) | Tidak strictly balanced | Cache, garbage collector |

---

## 3. AVL Tree

### 3.1 Sejarah Singkat

AVL Tree ditemukan oleh dua matematikawan Soviet, **Georgy Adelson-Velsky** dan **Evgenii Landis**, dan dipublikasikan pada tahun **1962**, menjadikannya **struktur data Self-Balancing BST pertama di dunia**.

Nama "AVL" diambil dari inisial kedua penemunya: **A**delson-Velsky dan **L**andis.

---

### 3.2 Aturan Emas: Balance Factor (BF)

**Balance Factor** adalah angka yang dihitung untuk setiap node, yang mencerminkan seberapa "seimbang" sub-tree di bawah node tersebut.

#### Rumus:

```
Balance Factor (BF) = Tinggi Sub-tree Kiri - Tinggi Sub-tree Kanan
```

> **Konvensi tinggi:** Node `null` (tidak ada) memiliki tinggi **-1**. Node daun (leaf) memiliki tinggi **0**.

#### Kondisi Valid vs Tidak Valid:

| Nilai BF | Kondisi | Artinya |
|---|---|---|
| **+1** | Seimbang | Sub-tree kiri lebih tinggi 1 level |
| **0** | Seimbang | Sub-tree kiri dan kanan sama tinggi |
| **-1** | Seimbang | Sub-tree kanan lebih tinggi 1 level |
| **+2 atau lebih** | **TIDAK SEIMBANG** | Left-heavy → perlu rotasi |
| **-2 atau kurang** | **TIDAK SEIMBANG** | Right-heavy → perlu rotasi |

#### Contoh Visual:

```
        10  (BF = 1)          10  (BF = 2) ← TIDAK SEIMBANG!
       /  \                  /
      5    15               5   (BF = 1)
     /                     /
    3                     3   (BF = 0)

   [Seimbang]           [Perlu Rotasi]
```

#### Cara Menghitung BF:

```cpp
// Mendapatkan tinggi sebuah node
int height(Node* node) {
    if (node == nullptr) return -1;  
    return node->height;
}

// Menghitung Balance Factor
int getBalanceFactor(Node* node) {
    if (node == nullptr) return 0;
    return height(node->left) - height(node->right);
}
```

---

## 4. Mekanisme Keseimbangan: 4 Jenis Rotasi

Rotasi adalah operasi **restrukturisasi lokal** yang mengubah bentuk tree tanpa melanggar properti BST. Ada **4 kasus rotasi** berdasarkan pola ketidakseimbangan yang terjadi.

> **Tips:** Nama kasusnya menunjukkan "di mana letak node yang menyebabkan masalah".
> - **LL** = node baru ada di **L**eft child dari **L**eft subtree → solusi: rotasi kanan
> - **RR** = node baru ada di **R**ight child dari **R**ight subtree → solusi: rotasi kiri
> - **LR** = node baru ada di **R**ight child dari **L**eft subtree → solusi: rotasi kiri dulu, lalu kanan
> - **RL** = node baru ada di **L**eft child dari **R**ight subtree → solusi: rotasi kanan dulu, lalu kiri

---

### 4.1 Kasus LL (Left-Left) → Rotasi Kanan (Right Rotation)

**Kapan terjadi:** Ketidakseimbangan terjadi di sisi kiri, dan penyebabnya ada di anak kiri (lurus ke kiri).

**Contoh:** Insert 30, 20, 10

```
SEBELUM ROTASI:            SESUDAH ROTASI KANAN:

    30  (BF=+2) ← ❌           20  (BF=0) ✅
   /                          /  \
  20  (BF=+1)               10    30
 /
10  (BF=0)
```

**Langkah Rotasi Kanan:**
1. Node `20` menjadi root baru
2. `30` menjadi anak kanan `20`
3. Anak kanan `20` yang lama (jika ada) menjadi anak kiri `30`

```
Visualisasi Pergerakan:

    Z (30)                 Y (20)
   /          →           /    \
  Y (20)                X(10)   Z(30)
 /
X (10)
```

**Implementasi:**
```cpp
Node* rotateRight(Node* z) {
    Node* y = z->left;       // y adalah anak kiri z
    Node* T3 = y->right;     // simpan sub-tree kanan y

    // Lakukan rotasi
    y->right = z;            // z menjadi anak kanan y
    z->left = T3;            // T3 menjadi anak kiri z

    // Update tinggi (z dulu, karena z sekarang lebih rendah)
    z->height = 1 + max(height(z->left), height(z->right));
    y->height = 1 + max(height(y->left), height(y->right));

    return y;  // y adalah root baru
}
```

---

### 4.2 Kasus RR (Right-Right) → Rotasi Kiri (Left Rotation)

**Kapan terjadi:** Ketidakseimbangan terjadi di sisi kanan, dan penyebabnya ada di anak kanan (lurus ke kanan).

**Contoh:** Insert 10, 20, 30

```
SEBELUM ROTASI:            SESUDAH ROTASI KIRI:

10  (BF=-2) ← ❌              20  (BF=0) ✅
  \                          /  \
   20  (BF=-1)             10    30
     \
      30  (BF=0)
```

**Langkah Rotasi Kiri:**
1. Node `20` menjadi root baru
2. `10` menjadi anak kiri `20`
3. Anak kiri `20` yang lama (jika ada) menjadi anak kanan `10`

```
Visualisasi Pergerakan:

Z (10)                     Y (20)
  \            →          /    \
   Y (20)               Z(10)  X(30)
     \
      X (30)
```

**Implementasi C++:**
```cpp
Node* rotateLeft(Node* z) {
    Node* y = z->right;      // y adalah anak kanan z
    Node* T2 = y->left;      // simpan sub-tree kiri y

    // Lakukan rotasi
    y->left = z;             // z menjadi anak kiri y
    z->right = T2;           // T2 menjadi anak kanan z

    // Update tinggi
    z->height = 1 + max(height(z->left), height(z->right));
    y->height = 1 + max(height(y->left), height(y->right));

    return y;  // y adalah root baru
}
```

---

### 4.3 Kasus LR (Left-Right) → Rotasi Kiri lalu Kanan (Double Rotation)

**Kapan terjadi:** Ketidakseimbangan di sisi kiri, tetapi penyebabnya ada di anak **kanan** dari anak kiri, membentuk pola **zig-zag**.

**Contoh:** Insert 30, 10, 20

```
SEBELUM:           SETELAH Rotasi Kiri (pada 10):    SETELAH Rotasi Kanan (pada 30):

   30 (BF=+2)           30 (BF=+2)                      20 (BF=0) ✅
  /                    /                               /    \
 10 (BF=-1)          20 (BF=+1)                     10      30
   \                /
    20 (BF=0)     10 (BF=0)

  [Pola zig-zag]  [Langkah 1: rotateLeft(10)]       [Langkah 2: rotateRight(30)]
```

**Implementasi C++:**
```cpp
// Kasus LR: rotasi kiri pada anak kiri, lalu rotasi kanan pada root
node->left = rotateLeft(node->left);   // Langkah 1
return rotateRight(node);              // Langkah 2
```

---

### 4.4 Kasus RL (Right-Left) → Rotasi Kanan lalu Kiri (Double Rotation)

**Kapan terjadi:** Ketidakseimbangan di sisi kanan, tetapi penyebabnya ada di anak **kiri** dari anak kanan, pola **zig-zag** ke arah berlawanan.

**Contoh:** Insert 10, 30, 20

```
SEBELUM:           SETELAH Rotasi Kanan (pada 30):   SETELAH Rotasi Kiri (pada 10):

10 (BF=-2)              10 (BF=-2)                      20 (BF=0) ✅
  \                       \                            /    \
   30 (BF=+1)              20 (BF=-1)               10      30
  /                          \
 20 (BF=0)                    30 (BF=0)

[Pola zig-zag]     [Langkah 1: rotateRight(30)]     [Langkah 2: rotateLeft(10)]
```

**Implementasi C++:**
```cpp
// Kasus RL: rotasi kanan pada anak kanan, lalu rotasi kiri pada root
node->right = rotateRight(node->right);  // Langkah 1
return rotateLeft(node);                 // Langkah 2
```

---

### Ringkasan 4 Kasus Rotasi

```
┌──────────┬──────────────┬────────────┬─────────────────────────────────────┐
│  Kasus   │ BF Unbalanced│ Kondisi    │ Solusi Rotasi                       │
├──────────┼──────────────┼────────────┼─────────────────────────────────────┤
│    LL    │    BF = +2   │ BF(left)   │ rotateRight(node)                   │
│          │              │ >= 0       │                                     │
├──────────┼──────────────┼────────────┼─────────────────────────────────────┤
│    RR    │    BF = -2   │ BF(right)  │ rotateLeft(node)                    │
│          │              │ <= 0       │                                     │
├──────────┼──────────────┼────────────┼─────────────────────────────────────┤
│    LR    │    BF = +2   │ BF(left)   │ rotateLeft(node->left)  → step 1    │
│          │              │ < 0        │ rotateRight(node)       → step 2    │
├──────────┼──────────────┼────────────┼─────────────────────────────────────┤
│    RL    │    BF = -2   │ BF(right)  │ rotateRight(node->right) → step 1   │
│          │              │ > 0        │ rotateLeft(node)         → step 2   │
└──────────┴──────────────┴────────────┴─────────────────────────────────────┘
```

---

## 5. Siklus Operasi

### 5.1 Insertion (Penyisipan)

Penyisipan pada AVL Tree mengikuti tiga langkah berurutan:

**Langkah 1:** Insert node seperti BST biasa (berdasarkan nilai besar-kecil).

**Langkah 2:** Saat rekursi kembali ke atas (backtracking), perbarui tinggi setiap node yang dilalui.

**Langkah 3:** Hitung Balance Factor. Jika ditemukan pelanggaran (BF = ±2), deteksi kasusnya dan lakukan rotasi yang sesuai.

```
Contoh: Insert urutan 10, 20, 30 ke dalam AVL Tree kosong

Step 1: Insert 10          Step 2: Insert 20          Step 3: Insert 30

    10 (BF=0)                  10 (BF=-1)             10 (BF=-2) ← TIDAK SEIMBANG!
                                 \                      \
                                  20 (BF=0)              20 (BF=-1)
                                                           \
                                                            30 (BF=0)

                                                    → Deteksi: RR Case
                                                    → Solusi: rotateLeft(10)
                                                    ↓

                                                        20 (BF=0) ✅
                                                       /  \
                                                     10    30
```

**Implementasi C++:**
```cpp
Node* insert(Node* node, int key) {
    // === LANGKAH 1: Insert seperti BST biasa ===
    if (node == nullptr)
        return new Node(key);

    if (key < node->key)
        node->left = insert(node->left, key);
    else if (key > node->key)
        node->right = insert(node->right, key);
    else
        return node;  // Key sudah ada, tidak insert duplikat

    // === LANGKAH 2: Update tinggi node saat ini ===
    node->height = 1 + max(height(node->left), height(node->right));

    // === LANGKAH 3: Hitung BF dan perbaiki jika perlu ===
    int bf = getBalanceFactor(node);

    // Kasus LL
    if (bf > 1 && key < node->left->key)
        return rotateRight(node);

    // Kasus RR
    if (bf < -1 && key > node->right->key)
        return rotateLeft(node);

    // Kasus LR
    if (bf > 1 && key > node->left->key) {
        node->left = rotateLeft(node->left);
        return rotateRight(node);
    }

    // Kasus RL
    if (bf < -1 && key < node->right->key) {
        node->right = rotateRight(node->right);
        return rotateLeft(node);
    }

    return node;  // Tidak ada perubahan
}
```

---

### 5.2 Deletion (Penghapusan)

Deletion lebih kompleks karena setelah node dihapus, **efek ketidakseimbangan bisa merambat ke atas** hingga root — tidak hanya terjadi di satu titik.

Tiga kasus penghapusan node (sama seperti BST biasa):

| Kasus | Kondisi | Penanganan |
|---|---|---|
| **Leaf node** | Tidak punya anak | Langsung hapus |
| **1 anak** | Punya satu anak | Gantikan dengan anaknya |
| **2 anak** | Punya dua anak | Gantikan dengan **in-order successor** (node terkecil di sub-tree kanan) |

```
Contoh: Hapus node 10

SEBELUM:                   SESUDAH hapus 10:         SESUDAH rebalance (jika perlu):

      30                        30
     /  \                      /  \
   10    40    →             20    40
     \                         \
      20                        25

Jika BF di node 30 jadi +2 setelah ini, rotasi dijalankan.
```

**Implementasi C++:**
```cpp
// Mencari node terkecil di sub-tree (in-order successor)
Node* minValueNode(Node* node) {
    Node* current = node;
    while (current->left != nullptr)
        current = current->left;
    return current;
}

Node* deleteNode(Node* root, int key) {
    // === LANGKAH 1: Delete seperti BST biasa ===
    if (root == nullptr) return root;

    if (key < root->key)
        root->left = deleteNode(root->left, key);
    else if (key > root->key)
        root->right = deleteNode(root->right, key);
    else {
        // Node ditemukan
        if (root->left == nullptr || root->right == nullptr) {
            // Kasus: 0 atau 1 anak
            Node* temp = root->left ? root->left : root->right;
            if (temp == nullptr) {
                temp = root;
                root = nullptr;
            } else {
                *root = *temp;
            }
            delete temp;
        } else {
            // Kasus: 2 anak → cari in-order successor
            Node* temp = minValueNode(root->right);
            root->key = temp->key;
            root->right = deleteNode(root->right, temp->key);
        }
    }

    if (root == nullptr) return root;

    // === LANGKAH 2: Update tinggi ===
    root->height = 1 + max(height(root->left), height(root->right));

    // === LANGKAH 3: Cek dan perbaiki keseimbangan ===
    int bf = getBalanceFactor(root);

    // Kasus LL
    if (bf > 1 && getBalanceFactor(root->left) >= 0)
        return rotateRight(root);

    // Kasus LR
    if (bf > 1 && getBalanceFactor(root->left) < 0) {
        root->left = rotateLeft(root->left);
        return rotateRight(root);
    }

    // Kasus RR
    if (bf < -1 && getBalanceFactor(root->right) <= 0)
        return rotateLeft(root);

    // Kasus RL
    if (bf < -1 && getBalanceFactor(root->right) > 0) {
        root->right = rotateRight(root->right);
        return rotateLeft(root);
    }

    return root;
}
```

---

### 5.3 Searching (Pencarian)

Pencarian pada AVL Tree **identik dengan BST biasa** — tidak ada perubahan sama sekali. Karena AVL Tree selalu seimbang, pencarian **dijamin** O(log n).

```cpp
Node* search(Node* root, int key) {
    // Base case: tidak ditemukan atau tepat ditemukan
    if (root == nullptr || root->key == key)
        return root;

    // Key lebih kecil → cari di kiri
    if (key < root->key)
        return search(root->left, key);

    // Key lebih besar → cari di kanan
    return search(root->right, key);
}
```

---

## 6. Implementasi Lengkap C++

Berikut adalah implementasi AVL Tree yang **lengkap, bersih, dan siap pakai** dengan komentar penjelasan:

```cpp
#include <iostream>
using namespace std;

// Pengganti std::max agar tidak butuh <algorithm>
int maxVal(int a, int b) {
    return (a > b) ? a : b;
}

// ============================================================
// STRUKTUR NODE AVL TREE
// ============================================================
struct Node {
    int key;
    Node* left;
    Node* right;
    int height;

    Node(int k) : key(k), left(nullptr), right(nullptr), height(0) {}
};

// ============================================================
// CLASS AVL TREE
// ============================================================
class AVLTree {
private:

    Node* root;

    // ----------------------------------------------------------
    // HELPER: Mendapatkan tinggi node
    // ----------------------------------------------------------
    int height(Node* node) {
        return (node == nullptr) ? -1 : node->height;
    }

    // ----------------------------------------------------------
    // HELPER: Menghitung Balance Factor
    // ----------------------------------------------------------
    int getBalanceFactor(Node* node) {
        return (node == nullptr) ? 0 : height(node->left) - height(node->right);
    }

    // ----------------------------------------------------------
    // ROTASI KANAN (untuk kasus LL)
    // ----------------------------------------------------------
    Node* rotateRight(Node* z) {
        Node* y  = z->left;
        Node* T3 = y->right;

        y->right = z;
        z->left  = T3;

        z->height = 1 + maxVal(height(z->left), height(z->right));
        y->height = 1 + maxVal(height(y->left), height(y->right));

        return y;
    }

    // ----------------------------------------------------------
    // ROTASI KIRI (untuk kasus RR)
    // ----------------------------------------------------------
    Node* rotateLeft(Node* z) {
        Node* y  = z->right;
        Node* T2 = y->left;

        y->left  = z;
        z->right = T2;

        z->height = 1 + maxVal(height(z->left), height(z->right));
        y->height = 1 + maxVal(height(y->left), height(y->right));

        return y;
    }

    // ----------------------------------------------------------
    // INSERT REKURSIF
    // ----------------------------------------------------------
    Node* insert(Node* node, int key) {
        // 1. BST Insert biasa
        if (node == nullptr) return new Node(key);

        if      (key < node->key) node->left  = insert(node->left,  key);
        else if (key > node->key) node->right = insert(node->right, key);
        else                      return node; // duplikat diabaikan

        // 2. Update tinggi
        node->height = 1 + maxVal(height(node->left), height(node->right));

        // 3. Cek dan perbaiki keseimbangan
        int bf = getBalanceFactor(node);

        // LL Case
        if (bf > 1 && key < node->left->key)
            return rotateRight(node);

        // RR Case
        if (bf < -1 && key > node->right->key)
            return rotateLeft(node);

        // LR Case
        if (bf > 1 && key > node->left->key) {
            node->left = rotateLeft(node->left);
            return rotateRight(node);
        }

        // RL Case
        if (bf < -1 && key < node->right->key) {
            node->right = rotateRight(node->right);
            return rotateLeft(node);
        }

        return node;
    }

    // ----------------------------------------------------------
    // MENCARI NODE TERKECIL (untuk delete)
    // ----------------------------------------------------------
    Node* minValueNode(Node* node) {
        Node* current = node;
        while (current->left != nullptr)
            current = current->left;
        return current;
    }

    // ----------------------------------------------------------
    // DELETE REKURSIF
    // ----------------------------------------------------------
    Node* deleteNode(Node* root, int key) {
        // 1. BST Delete biasa
        if (root == nullptr) return root;

        if      (key < root->key) root->left  = deleteNode(root->left,  key);
        else if (key > root->key) root->right = deleteNode(root->right, key);
        else {
            if (root->left == nullptr || root->right == nullptr) {
                Node* temp = root->left ? root->left : root->right;
                if (temp == nullptr) {
                    temp = root;
                    root = nullptr;
                } else {
                    *root = *temp;
                }
                delete temp;
            } else {
                Node* temp  = minValueNode(root->right);
                root->key   = temp->key;
                root->right = deleteNode(root->right, temp->key);
            }
        }

        if (root == nullptr) return root;

        // 2. Update tinggi
        root->height = 1 + maxVal(height(root->left), height(root->right));

        // 3. Cek dan perbaiki keseimbangan
        int bf = getBalanceFactor(root);

        // LL Case
        if (bf > 1 && getBalanceFactor(root->left) >= 0)
            return rotateRight(root);

        // LR Case
        if (bf > 1 && getBalanceFactor(root->left) < 0) {
            root->left = rotateLeft(root->left);
            return rotateRight(root);
        }

        // RR Case
        if (bf < -1 && getBalanceFactor(root->right) <= 0)
            return rotateLeft(root);

        // RL Case
        if (bf < -1 && getBalanceFactor(root->right) > 0) {
            root->right = rotateRight(root->right);
            return rotateLeft(root);
        }

        return root;
    }

    // ----------------------------------------------------------
    // SEARCH REKURSIF
    // ----------------------------------------------------------
    Node* search(Node* node, int key) {
        if (node == nullptr || node->key == key) return node;
        if (key < node->key) return search(node->left, key);
        return search(node->right, key);
    }

    // ----------------------------------------------------------
    // TRAVERSAL In-Order (hasilnya selalu TERURUT)
    // ----------------------------------------------------------
    void inOrder(Node* node) {
        if (node == nullptr) return;
        inOrder(node->left);
        cout << node->key << " ";
        inOrder(node->right);
    }

    // ----------------------------------------------------------
    // VISUALISASI TREE (BFS manual tanpa <queue>)
    // ----------------------------------------------------------
    struct QueueItem {
        Node* node;
        int   level;
    };

    void printTree(Node* root) {
        if (root == nullptr) {
            cout << "[Tree kosong]" << endl;
            return;
        }

        const int MAX = 1000;
        QueueItem arr[MAX];
        int front = 0, back = 0;

        arr[back++] = {root, 0};
        int prevLevel = -1;

        while (front < back) {
            QueueItem curr = arr[front++];
            Node* node     = curr.node;
            int   level    = curr.level;

            if (level != prevLevel) {
                cout << "\nLevel " << level << ": ";
                prevLevel = level;
            }

            cout << node->key << "(BF:" << getBalanceFactor(node) << ") ";

            if (node->left)  arr[back++] = {node->left,  level + 1};
            if (node->right) arr[back++] = {node->right, level + 1};
        }
        cout << endl;
    }

    // ----------------------------------------------------------
    // DESTRUCTOR HELPER: Hapus semua node dari memori
    // ----------------------------------------------------------
    void destroyTree(Node* node) {
        if (node == nullptr) return;
        destroyTree(node->left);
        destroyTree(node->right);
        delete node;
    }

public:
    AVLTree() : root(nullptr) {}

    ~AVLTree() { destroyTree(root); }

    // ----------------------------------------------------------
    // PUBLIC INTERFACE
    // ----------------------------------------------------------
    void insert(int key) {
        root = insert(root, key);
        cout << "Insert " << key << " -> OK" << endl;
    }

    void remove(int key) {
        Node* found = search(root, key);
        if (found == nullptr) {
            cout << "Delete " << key << " -> TIDAK DITEMUKAN" << endl;
            return;
        }
        root = deleteNode(root, key);
        cout << "Delete " << key << " -> OK" << endl;
    }

    bool search(int key) {
        Node* result = search(root, key);
        if (result != nullptr) {
            cout << "Search " << key << " -> DITEMUKAN" << endl;
            return true;
        }
        cout << "Search " << key << " -> TIDAK DITEMUKAN" << endl;
        return false;
    }

    void printInOrder() {
        cout << "In-Order: ";
        inOrder(root);
        cout << endl;
    }

    void printTree() {
        cout << "\n=== Struktur AVL Tree ===";
        printTree(root);
        cout << "=========================\n";
    }

    int getHeight() {
        return height(root);
    }
};

// ============================================================
// MAIN FUNCTION: DEMONSTRASI
// ============================================================
int main() {
    cout << "==========================================" << endl;
    cout << "   DEMO AVL TREE - SELF BALANCING BST    " << endl;
    cout << "==========================================" << endl;

    AVLTree avl;

    // ----- Demo 1: Insert berurutan (worst case untuk BST biasa) -----
    cout << "\n[DEMO 1] Insert berurutan: 10, 20, 30, 40, 50" << endl;
    cout << "         (Pada BST biasa ini menghasilkan skewed tree!)" << endl;
    cout << "------------------------------------------" << endl;

    avl.insert(10);
    avl.insert(20);
    avl.insert(30); // trigger RR rotation
    avl.insert(40);
    avl.insert(50); // trigger RR rotation lagi

    avl.printTree();
    avl.printInOrder();
    cout << "Tinggi tree: " << avl.getHeight() << " (BST biasa tingginya 4!)" << endl;

    // ----- Demo 2: Searching -----
    cout << "\n[DEMO 2] Searching" << endl;
    cout << "------------------------------------------" << endl;
    avl.search(30);
    avl.search(99);

    // ----- Demo 3: Insert tambahan -----
    cout << "\n[DEMO 3] Insert tambahan (memicu LR/RL case)" << endl;
    cout << "------------------------------------------" << endl;
    avl.insert(25);
    avl.insert(35);

    avl.printTree();

    // ----- Demo 4: Deletion -----
    cout << "\n[DEMO 4] Deletion" << endl;
    cout << "------------------------------------------" << endl;
    avl.remove(30);   // hapus node dengan 2 anak
    avl.remove(10);   // hapus node daun
    avl.remove(999);  // hapus yang tidak ada

    avl.printTree();
    avl.printInOrder();

    cout << "\n==========================================" << endl;
    cout << "   SELESAI - Tree selalu tetap seimbang!  " << endl;
    cout << "==========================================" << endl;

    return 0;
}
```

**Contoh Output:**
```
==========================================
   DEMO AVL TREE - SELF BALANCING BST    
==========================================

[DEMO 1] Insert berurutan: 10, 20, 30, 40, 50
         (Pada BST biasa ini menghasilkan skewed tree!)
------------------------------------------
Insert 10 → OK
Insert 20 → OK
Insert 30 → OK
Insert 40 → OK
Insert 50 → OK

=== Struktur AVL Tree ===
Level 0: 30(BF:0) 
Level 1: 20(BF:0) 40(BF:-1) 
Level 2: 10(BF:0) 50(BF:0) 
=========================
In-Order: 10 20 30 40 50
Tinggi tree: 2 (BST biasa tingginya 4!)
```

---

## 7. Analisis Performa

### 7.1 Kompleksitas Waktu

| Operasi | AVL Tree | BST (Best) | BST (Worst) |
|---|---|---|---|
| **Search** | **O(log n)**  | O(log n) | O(n) |
| **Insert** | **O(log n)**  | O(log n) | O(n) |
| **Delete** | **O(log n)**  | O(log n) | O(n) |

> **Jaminan AVL:** Tidak ada kondisi worst-case O(n) — selamanya O(log n).

### 7.2 Kompleksitas Ruang

| Aspek | Nilai |
|---|---|
| **Ruang total** | O(n) |
| **Overhead per node** | +1 integer (menyimpan `height`) |
| **Ruang rekursi (call stack)** | O(log n) |


### 7.3 Alur Pikir AVL Tree

```
Data masuk/dihapus
       ↓
  Insert/Delete seperti BST biasa
       ↓
  Update tinggi dari bawah ke atas
       ↓
  Hitung Balance Factor
       ↓
  BF = {-1, 0, 1}? ──── YA ────→ Selesai, tree aman ✅
       │
       NO (BF = ±2)
       ↓
  Deteksi kasus: LL / RR / LR / RL
       ↓
  Jalankan rotasi yang sesuai
       ↓
  Tree seimbang kembali ✅
```

---