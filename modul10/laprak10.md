# <h1 align="center">Laporan Praktikum Modul 10 - Tree (Bagian Pertama)</h1>

<p align="center">Hassan Donny Darmawan - 109082500030</p>

## Dasar Teori

## 1. Rekursif

Rekursif adalah proses pengulangan dengan cara memanggil dirinya sendiri. Sub program rekursif terus memanggil dirinya selama kondisi pemanggilan dipenuhi, dan prinsipnya berkaitan erat dengan induksi matematika. Contohnya perhitungan pangkat 2, yaitu `f(0) = 1` dan `f(x) = 2 * f(x - 1)` untuk `x > 0`.

Sub program rekursif harus memiliki dua hal, yaitu kondisi khusus yang menghentikan pemanggilan dan pemanggilan diri sendiri ketika kondisi khusus belum terpenuhi. Contoh penggunaannya adalah menghitung pangkat dan faktorial. Kelebihannya, kode menjadi lebih singkat dan mudah dipahami. Kekurangannya, rekursif memerlukan memori dan waktu lebih banyak untuk menyimpan dan menangani *activation record*, sehingga sering kali kurang efisien secara algoritmis. Karena itu rekursif sebaiknya dipakai jika penyelesaian secara iteratif sulit dilakukan, efisiensinya sudah memadai, atau kejelasan logika lebih penting daripada efisiensi.

## 2. Tree

*Tree* adalah struktur data non-linear yang digambarkan sebagai graf tak berarah, terhubung, dan tidak mengandung sirkuit. Berbeda dengan *list*, *stack*, dan *queue* yang bersifat linear, *tree* memiliki karakteristik berikut. *Tree* yang tidak berisi apa pun disebut *empty tree*, hanya ada satu *node* tanpa pendahulu yang disebut akar (*root*), dan semua *node* lainnya hanya memiliki satu *node* pendahulu.

Beberapa istilah penting pada *tree*:

- *Parent* dan *child*: *node* di atas disebut *parent*, dan *node* langsung di bawahnya disebut *child*.
- *Path*: lintasan dari satu *node* ke *node* lain, dengan panjang sebanyak sisi yang dilalui.
- *Sibling*: *node* yang memiliki *parent* yang sama.
- *Degree*: jumlah *child* pada sebuah *node*, dan *degree* maksimum dari semua *node* menjadi *degree* pohon.
- *Leaf*: *node* yang tidak memiliki *child* (*degree* 0).
- *Internal node*: *node* yang memiliki *child*.
- *Height* atau *depth*: jumlah maksimum *node* pada satu cabang *tree*.

## 3. Jenis-Jenis Tree

*Ordered tree* adalah pohon yang urutan anak-anaknya penting.

*Binary tree* adalah *tree* yang setiap *node*-nya hanya boleh memiliki maksimum 2 *child*. Jumlah maksimum *node* pada level `r` adalah `2^r`. Jenis-jenis *binary tree* antara lain:

- *Complete binary tree*: setiap level terisi penuh kecuali level terakhir. Pada *node* ke-`K`, *child* kirinya berada di `2K`, *child* kanannya di `2K + 1`, dan *parent*-nya di `⌊K/2⌋`.
- *Extended binary tree* (*2-tree*): setiap *node* memiliki tepat 0 atau 2 *child*. *Node* dengan 2 *child* disebut *internal node*, dan yang tanpa *child* disebut *external node*.
- *Binary search tree* (BST): *binary tree* terurut, di mana semua *child* kiri lebih kecil dari *parent*-nya dan semua *child* kanan lebih besar.
- *AVL tree*: BST yang selisih tinggi *subtree* kiri dan kanannya maksimal 1.
- *Heap tree*: *complete binary tree* yang *parent*-nya selalu lebih kecil dari kedua *child*-nya (*minimum heap*) atau selalu lebih besar (*maximum heap*).

## 4. Operasi pada Binary Search Tree

**Insert.** Jika data yang dimasukkan lebih kecil dari *node* yang ditunjuk, data dimasukkan ke *subtree* kiri, dan jika lebih besar dimasukkan ke *subtree* kanan. Proses ini diulang secara rekursif sampai menemukan tempat kosong.

**Update.** Jika setelah diubah posisi *node* tidak lagi sesuai aturan BST, maka dilakukan proses regenerasi agar *tree* kembali memenuhi kriteria BST.

**Search.** Pencarian dimulai dari *root*. Jika nilai yang dicari lebih kecil dari *node* yang ditunjuk, pencarian pindah ke *child* kiri, dan jika lebih besar pindah ke *child* kanan. Pencarian berhenti ketika nilai ditemukan atau *pointer* menunjuk `NULL`.

**Delete.** Ada tiga kasus. *Leaf* dapat langsung dihapus tanpa modifikasi, *node* dengan 1 *child* digantikan oleh *child*-nya, dan *node* dengan 2 *child* digantikan oleh nilai terbesar dari *subtree* kiri atau nilai terkecil dari *subtree* kanan.

**Most-left dan most-right.** *Most-left* adalah *node* paling kiri, yaitu nilai terkecil pada BST yang didapat dengan terus mengikuti *child* kiri dari *root*. *Most-right* adalah *node* paling kanan, yaitu nilai terbesar yang didapat dengan terus mengikuti *child* kanan.

## 5. Traversal pada Binary Tree

*Traversal* adalah proses mengunjungi seluruh *node* pada *tree*. Misalkan sebuah *tree* memiliki *root* `R`, *subtree* kiri `T1`, dan *subtree* kanan `T2`. Urutan kunjungannya adalah sebagai berikut.

- *Pre-order*: `R`, `T1`, `T2`, yaitu kunjungi *root*, lalu *subtree* kiri, lalu *subtree* kanan.
- *In-order*: `T1`, `R`, `T2`, yaitu kunjungi *subtree* kiri, lalu *root*, lalu *subtree* kanan.
- *Post-order*: `T1`, `T2`, `R`, yaitu kunjungi *subtree* kiri, lalu *subtree* kanan, lalu *root*.

Pada BST, hasil *in-order* selalu terurut dari nilai terkecil ke terbesar.

## 6. ADT Tree

*Abstract Data Type* (ADT) *tree* direpresentasikan dengan *linked list* di mana setiap `Node` menyimpan `info`, `left`, dan `right`. Operasi dasarnya meliputi pengecekan *tree* kosong (`EmptyTree`), pembuatan *tree* kosong (`CreateTree`), alokasi dan dealokasi memori (`alokasi`, `Dealokasi`), pencarian elemen, penambahan dan penghapusan *node* (`InsertBinTree`, `DelBinTree`), serta *traversal* (`PreOrder`, `InOrder`, `PostOrder`).
---

## Guided 1

## bst.h
```C++
#ifndef BST_H
#define BST_H
#define Nil NULL

#include <iostream>
using namespace std;

typedef struct BST *node;

struct Node {
    int angka;
    node left, right;
};

typedef node BinTree;

bool IsEmpty(BinTree tree);
void createTree(BinTree &tree);
node alokasi(int angka);
void dealokasi(node nodeHapus);

void insertNode(BinTree &tree, node nodeBaru);
void searchByData(BinTree tree, int angka);
void preorder(BinTree tree);
void inorder(BinTree tree);
void postorder(BinTree tree);

bool deleteNode(BinTree &tree, int angka);
node mostRight(BinTree tree);
node mostLeft(BinTree tree);
void deletetree(BinTree &tree);
int size(BinTree tree);
int height(BinTree tree);
#endif
```
## bst.cpp
```C++
#include "bst.h"
#include <iostream>

using namespace std;
// NOTE : parameter tree disini maksudnya merujuk ke node; baik itu node root atau node lain dari tree

bool isEmpty(BinTree tree)
{
    if (tree == Nil)
    {
        return true;
    }
    else
    {
        return false;
    }
}

void createTree(BinTree &tree)
{
    tree = Nil;
}

node alokasi(int angkaInput)
{
    node nodeBaru = new BST;
    nodeBaru->angka = angkaInput;
    nodeBaru->left = Nil;
    nodeBaru->right = Nil;
    return nodeBaru;
}

void dealokasi(node nodeHapus)
{
    delete nodeHapus;
}

void insertNode(BinTree &tree, node nodeBaru)
{
    if (tree == Nil)
    {
        tree = nodeBaru;
        cout << "Node " << nodeBaru->angka << " berhasil ditambahkan ke dalam tree!" << endl;
        return;
    }
    else if (nodeBaru->angka < tree->angka)
    {
        insertNode(tree->left, nodeBaru);
    }
    else if (nodeBaru->angka > tree->angka)
    {
        insertNode(tree->right, nodeBaru);
    }
}

void searchByData(BinTree tree, int angkaCari)
{
    if (isEmpty(tree) == true)
    {
        cout << "Tree kosong!" << endl;
    }
    else
    {
        node nodeBantu = tree;
        node parent = Nil;
        bool ketemu = false;
        while (nodeBantu != Nil)
        {
            if (angkaCari < nodeBantu->angka)
            {
                parent = nodeBantu;
                nodeBantu = nodeBantu->left;
            }
            else if (angkaCari > nodeBantu->angka)
            {
                parent = nodeBantu;
                nodeBantu = nodeBantu->right;
            }
            else if (angkaCari == nodeBantu->angka)
            {
                ketemu = true;
                break;
            }
        }
        if (ketemu == false)
        {
            cout << "Data tidak ditemukan" << endl;
        }
        else if (ketemu == true)
        {
            cout << "Data ditemukan didalam tree!" << endl;
            cout << "Data Angka : " << nodeBantu->angka << endl;

            // menampilkan parentnya & pengecekan sibling
            node sibling = Nil;
            if (parent != Nil)
            {
                cout << "Parent : " << parent->angka << endl;
                if (parent->left == nodeBantu)
                {
                    sibling = parent->right;
                }
                else if (parent->right == nodeBantu)
                {
                    sibling = parent->left;
                }
            }
            else
            {
                cout << "Parent : - (node root)" << endl;
            }

            // menampilkan siblingnya
            if (sibling != Nil)
            {
                cout << "Sibling : " << sibling->angka << endl;
            }
            else
            {
                cout << "Sibling : - " << endl;
            }

            // menampilkan childnya
            if (nodeBantu->left != Nil)
            {
                cout << "Child kiri : " << nodeBantu->left->angka << endl;
            }
            else if (nodeBantu->left == Nil)
            {
                cout << "Child kiri : -" << endl;
            }
            if (nodeBantu->right != Nil)
            {
                cout << "Child kanan : " << nodeBantu->right->angka << endl;
            }
            else if (nodeBantu->right == Nil)
            {
                cout << "Child kanan : -" << endl;
            }
        }
    }
}

void preOrder(BinTree tree)
{ // tengah - kiri - kanan atau root - child kiri - child kanan
    if (tree == Nil)
    {
        return;
    }
    cout << tree->angka << " - ";
    preOrder(tree->left);
    preOrder(tree->right);
}

void inOrder(BinTree tree)
{ // kiri - tengah - kanan atau child kiri - root - child kanan
    if (tree == Nil)
    {
        return;
    }
    inOrder(tree->left);
    cout << tree->angka << " - ";
    inOrder(tree->right);
}

void postOrder(BinTree tree)
{ // kiri - kanan - tengah atau child kiri - child kanan - root
    if (tree == Nil)
    {
        return;
    }
    postOrder(tree->left);
    postOrder(tree->right);
    cout << tree->angka << " - ";
}

bool deleteNode(BinTree &tree, int angka)
{
    if (tree == Nil)
    {
        return false; // data tidak ditemukan di subtree ini
    }
    else
    {
        if (angka < tree->angka)
        {
            return deleteNode(tree->left, angka);
        }
        else if (angka > tree->angka)
        {
            return deleteNode(tree->right, angka);
        }
        else
        {
            // jika node yang mau dihapus ditemukan
            // Case 1 : node yang mau dihapus adalah leaf
            if (tree->left == Nil && tree->right == Nil)
            {
                node tmp = tree;
                tree = Nil;
                dealokasi(tmp);
            }
            // Case 2 : node yang mau dihapus hanya punya right child
            else if (tree->left == Nil)
            {
                node tmp = tree;
                tree = tree->right;
                dealokasi(tmp);
            }
            // Case 3 : node yang mau dihapus hanya punya left child
            else if (tree->right == Nil)
            {
                node tmp = tree;
                tree = tree->left;
                dealokasi(tmp);
            }
            // Case 4 : jika node yang mau dihapus punya dua child, maka ambil mostleft dari subtree kanan untuk menggantikan node yang mau dihapus
            else
            {
                // mostleft dari subtree kanan = node successor (node penerus)
                node successor = mostLeft(tree->right);
                // salin data successor ke node saat ini
                tree->angka = successor->angka;
                // hapus successor pada subtree kanan
                return deleteNode(tree->right, successor->angka);
            }
            return true; // berhasil dihapus
        }
    }
}

node mostRight(BinTree tree)
{
    while (tree->right != Nil)
    {
        tree = tree->right;
    }
    return tree;
}

node mostLeft(BinTree tree)
{
    while (tree->left != Nil)
    {
        tree = tree->left;
    }
    return tree;
}

void deleteTree(BinTree &tree)
{
    if (tree == Nil)
    {
        return;
    }
    else
    {
        deleteTree(tree->left);
        deleteTree(tree->right);
        dealokasi(tree);
        tree = Nil;
    }
}

int size(BinTree tree)
{ // mengembalikan jumlah semua node
    if (isEmpty(tree) == true)
    {
        return 0;
    }
    else
    {
        return 1 + size(tree->left) + size(tree->right);
    }
    cout << endl;
}

int height(BinTree tree)
{ // mengembalikan jumlah level tree
    if (isEmpty(tree) == true)
    {
        return -1; // tree kosong jika height = -1
    }
    else
    {
        int hl = height(tree->left);
        int hr = height(tree->right);
        int maxHeight;
        if (hl > hr)
        {
            maxHeight = hl;
        }
        else
        {
            maxHeight = hr;
        }
        return 1 + maxHeight;
    }
    cout << endl;
}
```
## main.cpp
```C++
#include <iostream>
#include "bst.h"

using namespace std;

int main()
{
    BinTree tree;
    createTree(tree);

    int pilih, angka;

    do
    {
        cout << "========= MENU BST =========" << endl;
        cout << "1. Insert Node" << endl;
        cout << "2. Delete Node" << endl;
        cout << "3. Search Data" << endl;
        cout << "4. Tampilkan PreOrder" << endl;
        cout << "5. Tampilkan InOrder" << endl;
        cout << "6. Tampilkan PostOrder" << endl;
        cout << "7. Size Tree (jumlah node)" << endl;
        cout << "8. Height Tree (tinggi level)" << endl;
        cout << "9. Tampilkan mostright" << endl;
        cout << "10. Tampilkan mostleft" << endl;
        cout << "11. Delete Seluruh Tree" << endl;
        cout << "0. Keluar" << endl;
        cout << "pilihan anda : ";
        cin >> pilih;
        cout << endl;

        switch (pilih)
        {
        case 1:
            cout << "Masukkan angka: ";
            cin >> angka;
            insertNode(tree, alokasi(angka));
            cout << endl;
            break;

        case 2:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "Masukkan angka yang ingin dihapus: ";
                cin >> angka;
                if (deleteNode(tree, angka))
                {
                    cout << "Data " << angka << " berhasil dihapus!" << endl;
                }
                else
                {
                    cout << "Data " << angka << " tidak ditemukan!" << endl;
                }
            }
            cout << endl;
            break;

        case 3:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "Masukkan angka yang ingin dicari: ";
                cin >> angka;
                searchByData(tree, angka);
            }
            cout << endl;
            break;

        case 4:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "PreOrder : ";
                preOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 5:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "InOrder : ";
                inOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 6:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "PostOrder : ";
                postOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 7:
            cout << "Size Tree = " << size(tree) << endl;
            cout << endl;
            break;

        case 8:
            cout << "Height Tree = " << height(tree) << endl;
            cout << endl;
            break;

        case 9:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
                cout << endl;
            }
            else
            {
                cout << "Mostright : " << mostRight(tree)->angka << endl;
                cout << endl;
            }
            break;

        case 10:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
                cout << endl;
            }
            else
            {
                cout << "Mostleft : " << mostLeft(tree)->angka << endl;
                cout << endl;
            }
            break;

        case 11:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                deleteTree(tree);
                cout << "Seluruh tree berhasil dihapus!" << endl;
            }
            cout << endl;
            break;

        case 0:
            cout << "Keluar dari program..." << endl;
            break;

        default:
            cout << "Pilihan tidak valid!" << endl;
            break;
        }

    } while (pilih != 0);

    return 0;
}
```

## Penjelasan Kode
Program ini membuat *Binary Search Tree* (BST) dengan menu interaktif. Di `bst.h`, setiap *node* menyimpan `angka`, `left`, dan `right`, dan `BinTree` adalah *pointer* ke *root*. Saat `tree = Nil`, artinya *tree* masih kosong. Data yang lebih kecil dari *parent* diletakkan di kiri, dan yang lebih besar di kanan.

Di `bst.cpp`, `insertNode()` menambah data secara rekursif dan mengabaikan angka yang sudah ada. `searchByData()` mencari data dengan `while` lalu menampilkan *parent*, *sibling*, dan kedua *child*-nya. `preOrder()`, `inOrder()`, dan `postOrder()` menampilkan isi *tree* sesuai urutan kunjungannya. `deleteNode()` menangani empat kasus, yaitu *leaf* langsung dihapus, *node* dengan satu *child* digantikan *child*-nya, dan *node* dengan dua *child* diganti nilainya dengan `mostLeft()` dari *subtree* kanan. `mostLeft()` dan `mostRight()` mencari nilai terkecil dan terbesar, `deleteTree()` menghapus semua *node*, `size()` menghitung jumlah *node*, dan `height()` menghitung tinggi *tree* (kosong = -1).

Di `main()`, menu ditampilkan dengan `do-while` sampai pengguna memilih 0, dan setiap pilihan memanggil fungsi yang sesuai setelah mengecek `isEmpty()`.


## Unguided 1

### 1. Buatlah ADT Queue menggunakan ARRAY sebagai berikut di dalam file “queue.h”:

## bstree.h
```C++
#ifndef BSTREE_H
#define BSTREE_H

#include <iostream>
#define Nil NULL

using namespace std;

typedef int infotype;
typedef struct Node *address;

struct Node {
    infotype info;
    address left;
    address right;
};

address alokasi(infotype x);
void insertNode(address &root, infotype x);
address findNode(infotype x, address root);
void printInorder(address root);
void printPreorder(address root);
void printPostorder(address root);

int hitungJumlahNode(address root);
int hitungTotalInfo(address root, int start);
int hitungKedalaman(address root, int start);

#endif
```
## bstree.cpp
```C++
#include "bstree.h"

address alokasi(infotype x) {
    address p = new Node;
    p->info = x;
    p->left = Nil;
    p->right = Nil;
    return p;
}

void insertNode(address &root, infotype x) {
    if (root == Nil) {
        root = alokasi(x);
    } else if (x < root->info) {
        insertNode(root->left, x);
    } else if (x > root->info) {
        insertNode(root->right, x);
    }
}

address findNode(infotype x, address root) {
    if (root == Nil || root->info == x) {
        return root;
    } else if (x < root->info) {
        return findNode(x, root->left);
    } else {
        return findNode(x, root->right);
    }
}

void printInorder(address root) {
    if (root != Nil) {
        printInorder(root->left);
        cout << root->info << " - ";
        printInorder(root->right);
    }
}

void printPreorder(address root) {
    if (root != Nil) {
        cout << root->info << " - ";
        printPreorder(root->left);
        printPreorder(root->right);
    }
}

void printPostorder(address root) {
    if (root != Nil) {
        printPostorder(root->left);
        printPostorder(root->right);
        cout << root->info << " - ";
    }
}

int hitungJumlahNode(address root) {
    if (root == Nil) {
        return 0;
    }
    return 1 + hitungJumlahNode(root->left) + hitungJumlahNode(root->right);
}

int hitungTotalInfo(address root, int start) {
    if (root == Nil) {
        return start;
    }
    start = start + root->info;
    start = hitungTotalInfo(root->left, start);
    start = hitungTotalInfo(root->right, start);
    return start;
}

int hitungKedalaman(address root, int start) {
    if (root == Nil) {
        return start;
    }
    int kiri = hitungKedalaman(root->left, start + 1);
    int kanan = hitungKedalaman(root->right, start + 1);
    if (kiri > kanan) {
        return kiri;
    }
    return kanan;
}
```
## main.cpp
```C++
#include <iostream>
#include "bstree.h"

using namespace std;

int main() {
    cout << "Hello World" << endl;
    address root = Nil;
    insertNode(root, 1);
    insertNode(root, 2);
    insertNode(root, 6);
    insertNode(root, 4);
    insertNode(root, 5);
    insertNode(root, 3);
    insertNode(root, 6);
    insertNode(root, 7);

    printInorder(root);
    cout << "\n";
    cout << "kedalaman : " << hitungKedalaman(root, 0) << endl;
    cout << "jumlah node : " << hitungJumlahNode(root) << endl;
    cout << "total : " << hitungTotalInfo(root, 0) << endl;

    address root2 = Nil;
    insertNode(root2, 6);
    insertNode(root2, 4);
    insertNode(root2, 7);
    insertNode(root2, 2);
    insertNode(root2, 5);
    insertNode(root2, 1);
    insertNode(root2, 3);

    cout << "\npre-order : ";
    printPreorder(root2);
    cout << "\npost-order : ";
    printPostorder(root2);
    cout << endl;

    return 0;
}
```

##### Output 1

![Screenshot Output unguided 1_1](https://github.com/hass4ndonnydarmawan/109082500030_Hassan-Donny-Darmawan_SDT/blob/main/modul10/output/1.png)

## Penjelasan Kode
Program ini membuat *Binary Search Tree* (BST) dengan *linked list*, di mana setiap `Node` menyimpan `info`, `left`, dan `right`. Data yang lebih kecil dari *parent* diletakkan di kiri, dan yang lebih besar di kanan. Saat `root = Nil`, artinya *tree* masih kosong.

Di `bstree.cpp`, `insertNode()` dan `findNode()` bekerja secara rekursif dengan membandingkan data ke kiri atau kanan, dan data yang sudah ada diabaikan. `printInorder()`, `printPreorder()`, dan `printPostorder()` menampilkan isi *tree* sesuai urutan kunjungannya. `hitungJumlahNode()` menghitung banyak *node*, `hitungTotalInfo()` menjumlahkan semua `info`, dan `hitungKedalaman()` mencari jalur terpanjang dari *root*.

Di `main()`, angka 6 yang kedua ditolak sehingga *tree* berisi 7 *node*. Hasilnya *in-order* 1 - 2 - 3 - 4 - 5 - 6 - 7, kedalaman 5, jumlah *node* 7, dan total 28. Untuk *tree* pada Gambar 10-18, hasil *pre-order* adalah 6 - 4 - 2 - 1 - 3 - 5 - 7 dan *post-order* adalah 1 - 3 - 2 - 5 - 4 - 7 - 6.
````

````
## Kesimpulan

Berdasarkan praktikum yang telah dilakukan, dapat disimpulkan bahwa *tree* adalah struktur data non-linear yang terdiri dari *node* dengan hubungan *parent* dan *child*, di mana hanya ada satu *root* dan setiap *node* lainnya memiliki satu *parent*. *Binary Search Tree* (BST) adalah *binary tree* terurut, yaitu data yang lebih kecil dari *parent* diletakkan di *subtree* kiri dan data yang lebih besar di *subtree* kanan. Hal ini terbukti pada program, di mana angka 1, 2, 6, 4, 5, 3, 6, dan 7 yang dimasukkan secara acak tetap menghasilkan keluaran *in-order* yang terurut, yaitu 1 - 2 - 3 - 4 - 5 - 6 - 7.

Operasi pada BST, seperti `insertNode()`, `findNode()`, dan fungsi penghitungan (`hitungJumlahNode()`, `hitungTotalInfo()`, `hitungKedalaman()`), paling mudah dibuat dengan fungsi rekursif karena setiap *subtree* juga merupakan BST. Setiap fungsi rekursif harus memiliki kondisi berhenti, yang pada praktikum ini adalah ketika *pointer* bernilai `Nil`. Angka 6 yang dimasukkan dua kali hanya tersimpan satu kali, sehingga jumlah *node* menjadi 7, kedalaman 5, dan total `info` 28.

Ada tiga cara *traversal* pada *binary tree* yang mengunjungi *node* yang sama dengan urutan berbeda. Pada *tree* di Gambar 10-18, hasilnya adalah sebagai berikut:

| *Traversal* | Urutan kunjungan | Hasil |
|-------------|------------------|-------|
| *Pre-order* | *root*, kiri, kanan | 6 - 4 - 2 - 1 - 3 - 5 - 7 |
| *In-order* | kiri, *root*, kanan | 1 - 2 - 3 - 4 - 5 - 6 - 7 |
| *Post-order* | kiri, kanan, *root* | 1 - 3 - 2 - 5 - 4 - 7 - 6 |

Dari ketiganya, *in-order* adalah yang menghasilkan data terurut pada BST, sedangkan *pre-order* berguna untuk menyalin struktur *tree* dan *post-order* berguna untuk menghapus *tree* karena *child* dikunjungi lebih dulu daripada *parent*. Rekursif membuat kode lebih singkat dan mudah dipahami, tetapi memerlukan memori dan waktu tambahan untuk menyimpan *activation record*.

## Referensi

[1] Modul Praktikum Struktur Data — Modul 10: Tree (Bagian Pertama), Fakultas Informatika, Telkom University.
<br>[2] Cormen, T. H., Leiserson, C. E., Rivest, R. L., & Stein, C. (2009). *Introduction to Algorithms* (3rd ed.). MIT Press.
<br>[3] Weiss, M. A. (2013). *Data Structures and Algorithm Analysis in C++* (4th ed.). Pearson.
<br>[4] Stroustrup, B. (2013). *The C++ Programming Language* (4th ed.). Addison-Wesley.
<br>[5] cplusplus.com. *Data Structures (struct)*. https://cplusplus.com/doc/tutorial/structures/
<br>[6] cplusplus.com. *Pointers*. https://cplusplus.com/doc/tutorial/pointers/
<br>[7] cplusplus.com. *Functions*. https://cplusplus.com/doc/tutorial/functions/