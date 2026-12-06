# <h1 align="center">Laporan Praktikum Modul 13 - MLL</h1>

<p align="center">Hassan Donny Darmawan - 109082500030</p>

# Dasar Teori

## 1. Multi Linked List

Multi Linked List adalah sekumpulan list yang berbeda tetapi saling berhubungan. Setiap elemen dalam multi linked list dapat membentuk list sendiri. Biasanya ada list yang berperan sebagai list induk dan list lain yang berperan sebagai list anak.

Sebagai contoh, pada data pegawai dan anak pegawai terdapat dua buah list, yaitu list pegawai dan list anak. Setiap elemen pada list pegawai menunjuk ke satu list anak miliknya sendiri. Dalam hal ini list pegawai adalah list induk dan list anak adalah list anaknya.

## 2. Struktur Data

Setiap elemen induk menyimpan info, sebuah list anak, serta pointer ke elemen induk sebelum dan sesudahnya. Setiap elemen anak menyimpan info dan pointer ke elemen anak sebelum dan sesudahnya.

```cpp
struct elemen_list_anak {
    infotypeanak info;
    address_anak next;
    address_anak prev;
};

struct listanak {
    address_anak first;
    address_anak last;
};

struct elemen_list_induk {
    infotypeinduk info;
    listanak lanak;
    address next;
    address prev;
};

struct listinduk {
    address first;
    address last;
};
```

List dinyatakan kosong jika `first` bernilai `Nil`. Setiap elemen dapat diakses melalui pointer `P->info`, `P->next`, dan `P->prev`.

## 3. Operasi Insert

### 3.1 Insert Anak

Untuk menambahkan elemen anak, elemen induknya harus diketahui terlebih dahulu. Langkah-langkahnya:

1. Buat elemen anak baru dengan fungsi alokasi.
2. Cari elemen induk yang dituju menggunakan fungsi `findElm`.
3. Sisipkan elemen anak baru pada list anak milik induk tersebut. Pada modul ini penyisipan dilakukan di posisi terakhir (insert last).

### 3.2 Insert Induk

Penyisipan elemen induk memakai konsep yang sama dengan insert pada Singly Linked List, Doubly Linked List, dan Circular Linked List, yaitu insert first, insert after, dan insert last.

## 4. Operasi Delete

### 4.1 Delete Anak

Sama seperti insert anak, delete anak juga mengharuskan induknya diketahui terlebih dahulu. Setelah induk ditemukan, elemen anak dihapus dari list anak milik induk tersebut (delete first, delete after, atau delete last), lalu memorinya dikembalikan ke sistem dengan dealokasi.

### 4.2 Delete Induk

Ketika elemen induk dihapus, seluruh anak yang dimiliki induk tersebut juga harus dihapus. Jika tidak, elemen anak akan tertinggal di memori tanpa ada induk yang menunjuknya. Urutan prosesnya: hapus semua elemen anak, lepaskan elemen induk dari list induk, lalu dealokasi elemen induk.

## 5. Operasi Dasar pada ADT Multi Linked List

| Kelompok | Operasi |
|---|---|
| Pengecekan list | `ListEmpty`, `ListEmptyAnak` |
| Pembuatan list | `CreateList`, `CreateListAnak` |
| Manajemen memori | `alokasi`, `alokasiAnak`, `dealokasi`, `dealokasiAnak` |
| Pencarian | `findElm`, `fFindElm`, `fFindElmanak`, `findBefore`, `findBeforeAnak` |
| Penambahan | `insertFirst`, `insertAfter`, `insertLast` (induk dan anak) |
| Penghapusan | `delFirst`, `delAfter`, `delLast`, `delP` (induk dan anak) |
| Proses elemen | `printInfo`, `nbList`, `printInfoAnak`, `nbListAnak` |
| Proses list | `delAll` |

## 6. Circular Linked List

Circular Linked List adalah linked list yang elemen terakhirnya menunjuk kembali ke elemen pertama, sehingga list membentuk lingkaran dan tidak ada pointer yang bernilai `Nil` selama list tidak kosong. Karena itu, penelusuran list tidak berhenti ketika menemukan `Nil`, melainkan ketika kembali ke elemen pertama (`First`).

Pada latihan, ADT circular list menyimpan data mahasiswa (nama, NIM, jenis kelamin, dan IPK) dengan operasi `CreateList`, `alokasi`, `dealokasi`, `insertFirst`, `insertAfter`, `insertLast`, `deleteFirst`, `deleteAfter`, `deleteLast`, `findElm` (pencarian berdasarkan NIM), dan `printInfo`.
---

## Guided 1

## mll.h
```C++
#ifndef MLL_H
#define MLL_H

#include <iostream>
#include <string>

using namespace std;

struct DataMakanan
{
    string idMakanan;
    string namaMakanan;
    float harga;
};

struct kategoriMakanan
{
    string idKategori;
    string namaKategori;
};

typedef struct nodeParent *NodeParent;
typedef struct nodeChild *NodeChild;

struct nodeChild
{
    DataMakanan isidata;
    NodeChild next;
    NodeChild prev;
};

struct listAnak
{
    NodeChild first;
    NodeChild last;
};

struct nodeParent
{
    kategoriMakanan isidata;
    NodeParent next;
    NodeParent prev;
    listAnak L_anak;
};

struct listInduk
{
    NodeParent first;
    NodeParent last;
};

bool IsEmptyInduk(listInduk Linduk);
bool IsEmptyAnak(listAnak Lanak);
void createListInduk(listInduk &Linduk);
void createListAnak(listAnak &Lanak);

NodeParent alokasiNodeParent(string idKategori, string namaKategori);
NodeChild alokasiNodeChild(string idMakanan, string namaMakanan, float harga);
void dealokasiNodeChild(NodeChild &nodeAnak);
void dealokasiNodeParent(NodeParent &nodeInduk);

void insertFirstInduk(listInduk &Linduk, NodeParent nodebaruParent);
void insertLastInduk(listInduk &Linduk, NodeParent nodebaruParent);
void insertAfterParent(listInduk &Linduk, NodeParent nodebaruParent, NodeParent nodeInduk);
void deleteFirstParent(listInduk &Linduk);
void deleteLastParent(listInduk &Linduk);
void deleteAfterParent(listInduk &Linduk, NodeParent nodePrev);
void findParentByID(listInduk Linduk, string IDcari, string newNamaKategori);

void insertFirstChild(listAnak &Lanak, NodeChild nodebaruChild);
void insertLastChild(listAnak &Lanak, NodeChild nodebaruChild);
void insertAfterChild(listAnak &Lanak, NodeChild nodebaruChild, NodeChild nodeprevChild);
void deleteFirstChild(listAnak &Lanak);
void deleteLastChild(listAnak &Lanak);
void deleteAfterChild(listAnak &Lanak, NodeChild nodeprev);
void findChildByID(listInduk &Linduk, string IDcari);
void updateDataChildByID(listInduk &Linduk, string IDcari, string newNamaMakanan, float newHarga);

void printStrukturMLL(listInduk &Linduk);
void printListInduk(listInduk &Linduk);
void printListAnak(listInduk &Linduk, NodeParent nodeInduk);

void hapusListInduk(listInduk &Linduk);
void hapusListAnak(listAnak &Lanak);

#endif
```
## mll.cpp
```C++
#include "mll.h"
#include <iostream>
#include <string>

using namespace std;

// isEmpty & create list
bool isEmptyInduk(listInduk LInduk)
{
    if (LInduk.first == NULL)
    {
        return true;
    }
    else
    {
        return false;
    }
}

bool isEmptyAnak(listAnak LAnak)
{
    if (LAnak.first == NULL)
    {
        return true;
    }
    else
    {
        return false;
    }
}

void createListInduk(listInduk &LInduk)
{
    LInduk.first = LInduk.last = NULL;
}

void createListAnak(listAnak &LAnak)
{
    LAnak.first = LAnak.last = NULL;
}

// alokasi & dealokasi
NodeParent alokasiNodeParent(string idKategori, string namaKategori)
{
    NodeParent nodeBaruParent = new nodeParent;
    nodeBaruParent->isidata.idKategori = idKategori;
    nodeBaruParent->isidata.namaKategori = namaKategori;
    nodeBaruParent->next = NULL;
    nodeBaruParent->prev = NULL;
    createListAnak(nodeBaruParent->L_Anak);
    return nodeBaruParent;
}

NodeChild alokasiNodeChild(string idMakanan, string namaMakanan, float harga)
{
    NodeChild nodeBaruChild = new nodeChild;
    nodeBaruChild->isidata.idMakanan = idMakanan;
    nodeBaruChild->isidata.namaMakanan = namaMakanan;
    nodeBaruChild->isidata.harga = harga;
    nodeBaruChild->next = NULL;
    nodeBaruChild->prev = NULL;
    return nodeBaruChild;
}

void dealokasiNodeChild(NodeChild &nodeAnak)
{
    if (nodeAnak != NULL)
    {
        nodeAnak->next = nodeAnak->prev = NULL;
        delete nodeAnak;
        nodeAnak = NULL;
    }
}

void dealokasiNodeParent(NodeParent &nodeInduk)
{
    if (nodeInduk != NULL)
    {
        nodeInduk->next = nodeInduk->prev = NULL;
        delete nodeInduk;
        nodeInduk = NULL;
    }
}

// operasi pada parent
void insertFirstParent(listInduk &LInduk, NodeParent nodeBaruParent)
{
    if (isEmptyInduk(LInduk) == true)
    {
        LInduk.first = LInduk.last = nodeBaruParent;
    }
    else
    {
        nodeBaruParent->next = LInduk.first;
        LInduk.first->prev = nodeBaruParent;
        LInduk.first = nodeBaruParent;
    }
    cout << "Node parent " << nodeBaruParent->isidata.namaKategori << " berhasil ditambahkan kedalam urutan pertama di list Induk!" << endl;
}

void insertLastParent(listInduk &LInduk, NodeParent nodeBaruParent)
{
    if (isEmptyInduk(LInduk) == true)
    {
        LInduk.first = LInduk.last = nodeBaruParent;
    }
    else
    {
        nodeBaruParent->prev = LInduk.last;
        LInduk.last->next = nodeBaruParent;
        LInduk.last = nodeBaruParent;
    }
    cout << "Node parent " << nodeBaruParent->isidata.namaKategori << " berhasil ditambahkan kedalam urutan terakhir di list Induk!" << endl;
}

void insertAfterParent(listInduk &LInduk, NodeParent nodeBaruParent, NodeParent nodePrevParent)
{
    if (nodePrevParent == NULL)
    {
        cout << "Node Prev Parent tidak valid!" << endl;
    }
    else
    {
        if (nodePrevParent == LInduk.last)
        {
            insertLastParent(LInduk, nodeBaruParent);
            return;
        }
        else
        {
            nodeBaruParent->next = nodePrevParent->next;
            nodeBaruParent->prev = nodePrevParent;
            (nodePrevParent->next)->prev = nodeBaruParent;
            nodePrevParent->next = nodeBaruParent;
            cout << "Node parent " << nodeBaruParent->isidata.namaKategori << " berhasil ditambahkan kedalam list induk setelah node parent " << nodePrevParent->isidata.namaKategori << endl;
        }
    }
}

void deleteFirstParent(listInduk &LInduk)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List Induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeHapus = LInduk.first;
        if (LInduk.first == LInduk.last)
        { // KASUS KHUSUS 1 ELEMEN
            LInduk.first = NULL;
            LInduk.last = NULL;
        }
        else
        {
            LInduk.first = LInduk.first->next;
            LInduk.first->prev = NULL;
            nodeHapus->next = NULL;
        }
        if (nodeHapus->L_Anak.first != NULL)
        {
            hapusListAnak(nodeHapus->L_Anak);
        }
        dealokasiNodeParent(nodeHapus);
        cout << "Node pertama list induk berhasil dihapus beserta anak-anaknya!" << endl;
    }
}

void deleteLastParent(listInduk &LInduk)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List Induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeHapus = LInduk.last;
        if (LInduk.first == LInduk.last)
        {
            LInduk.first = NULL;
            LInduk.last = NULL;
        }
        else
        {
            LInduk.last = LInduk.last->prev;
            nodeHapus->prev = NULL;
            LInduk.last->next = NULL;
        }
        if (nodeHapus->L_Anak.first != NULL)
        {
            hapusListAnak(nodeHapus->L_Anak);
        }
        dealokasiNodeParent(nodeHapus);
        cout << "Node terakhir list induk berhasil dihapus beserta anak-anaknya!" << endl;
    }
}

void deleteAfterParent(listInduk &LInduk, NodeParent nodePrev)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List induk kosong!" << endl;
    }
    else
    {
        if (nodePrev != NULL && nodePrev->next != NULL)
        {
            NodeParent nodeHapus = nodePrev->next;
            nodePrev->next = nodeHapus->next;
            if (nodeHapus->next != NULL)
            {
                (nodeHapus->next)->prev = nodePrev;
            }
            else
            {
                LInduk.last = nodePrev;
            }
            nodeHapus->next = NULL;
            if (nodeHapus->L_Anak.first != NULL)
            {
                hapusListAnak(nodeHapus->L_Anak);
            }
            dealokasiNodeParent(nodeHapus);
            cout << "Node parent setelah node " << nodePrev->isidata.namaKategori << " berhasil dihapus beserta anak-anaknya!" << endl;
        }
        else
        {
            cout << "Node prev tidak valid!" << endl;
        }
    }
}

void findParentByID(listInduk &LInduk, string IDCari)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeBantu = LInduk.first;
        int index = 1;
        int ketemu = false;
        while (nodeBantu != NULL)
        {
            if (nodeBantu->isidata.idKategori == IDCari)
            {
                cout << "Data ID parent ditemukan pada list induk posisi ke-" << index << "!" << endl;
                cout << "ID : " << nodeBantu->isidata.idKategori << endl;
                cout << "Posisi dalam list induk : posisi ke-" << index << endl;
                cout << "Nama Kategori : " << nodeBantu->isidata.namaKategori << endl;
                ketemu = true;
                break;
            }
            else
            {
                nodeBantu = nodeBantu->next;
                index++;
            }
        }
        if (!ketemu)
        {
            cout << "Data ID parent tidak ditemukan didalam list induk!" << endl;
        }
    }
}

void updateDataParentByID(listInduk &LInduk, string IDCari, string newNamaKategori)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List Induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeBantu = LInduk.first;
        bool ketemu = false;
        while (nodeBantu != NULL)
        {
            if (nodeBantu->isidata.idKategori == IDCari)
            {
                // Proses Update
                nodeBantu->isidata.namaKategori = newNamaKategori;
                cout << "Update Parent Berhasil!" << endl;
                cout << "Node parent dengan ID " << IDCari << " berhasil diupdate menjadi : " << endl;
                cout << "Nama Kategori baru  : " << newNamaKategori << endl;
                ketemu = true;
                break;
            }
            else
            {
                nodeBantu = nodeBantu->next;
            }
        }
        if (!ketemu)
        {
            cout << "Parent dengan ID " << IDCari << " tidak ditemukan" << endl;
        }
    }
}

// operasi pada child
void insertFirstChild(listAnak &LAnak, NodeChild nodeBaruChild)
{
    if (isEmptyAnak(LAnak))
    {
        LAnak.first = LAnak.last = nodeBaruChild;
    }
    else
    {
        nodeBaruChild->next = LAnak.first;
        LAnak.first->prev = nodeBaruChild;
        LAnak.first = nodeBaruChild;
    }
    cout << "Node child " << nodeBaruChild->isidata.namaMakanan << " berhasil ditambahkan kedalam urutan pertama di list Anak!" << endl;
}

void insertLastChild(listAnak &LAnak, NodeChild nodeBaruChild)
{
    if (isEmptyAnak(LAnak))
    {
        LAnak.first = LAnak.last = nodeBaruChild;
    }
    else
    {
        nodeBaruChild->prev = LAnak.last;
        LAnak.last->next = nodeBaruChild;
        LAnak.last = nodeBaruChild;
    }
    cout << "Node child " << nodeBaruChild->isidata.namaMakanan << " berhasil ditambahkan kedalam urutan terakhir di list Anak!" << endl;
}

void insertAfterChild(listAnak &LAnak, NodeChild nodeBaruChild, NodeChild nodePrevChild)
{
    if (nodePrevChild == NULL)
    {
        cout << "Node Prev Parent tidak valid!" << endl;
    }
    else
    {
        if (nodePrevChild == LAnak.last)
        {
            insertLastChild(LAnak, nodeBaruChild);
            return;
        }
        else
        {
            nodeBaruChild->next = nodePrevChild->next;
            nodeBaruChild->prev = nodePrevChild;
            (nodePrevChild->next)->prev = nodeBaruChild;
            nodePrevChild->next = nodeBaruChild;
            cout << "Node child " << nodeBaruChild->isidata.namaMakanan << " berhasil ditambahkan kedalam list anak setelah node child " << nodePrevChild->isidata.namaMakanan << endl;
        }
    }
}

void deleteFirstChild(listAnak &LAnak)
{
    if (isEmptyAnak(LAnak) == true)
    {
        cout << "List anak kosong!" << endl;
    }
    else
    {
        NodeChild nodeHapus = LAnak.first;
        if (LAnak.first == LAnak.last)
        { // KASUS KHUSUS 1 ELEMEN
            LAnak.first = NULL;
            LAnak.last = NULL;
        }
        else
        {
            LAnak.first = LAnak.first->next;
            LAnak.first->prev = NULL;
            nodeHapus->next = NULL;
        }
        dealokasiNodeChild(nodeHapus);
        cout << "Node pertama list anak berhasil dihapus!" << endl;
    }
}

void deleteLastChild(listAnak &LAnak)
{
    if (isEmptyAnak(LAnak) == true)
    {
        cout << "List anak kosong!" << endl;
    }
    else
    {
        NodeChild nodeHapus = LAnak.last;
        if (LAnak.first == LAnak.last)
        {
            LAnak.first = NULL;
            LAnak.last = NULL;
        }
        else
        {
            LAnak.last = LAnak.last->prev;
            nodeHapus->prev = NULL;
            LAnak.last->next = NULL;
        }
        dealokasiNodeChild(nodeHapus);
        cout << "Node terakhir list anak berhasil dihapus!" << endl;
    }
}

void deleteAfterChild(listAnak &LAnak, NodeChild nodePrev)
{
    if (isEmptyAnak(LAnak) == true)
    {
        cout << "List induk kosong!" << endl;
    }
    else
    {
        if (nodePrev != NULL && nodePrev->next != NULL)
        {
            NodeChild nodeHapus = nodePrev->next;
            nodePrev->next = nodeHapus->next;
            if (nodeHapus->next != NULL)
            {
                (nodeHapus->next)->prev = nodePrev;
            }
            else
            {
                LAnak.last = nodePrev;
            }
            nodeHapus->next = NULL;
            dealokasiNodeChild(nodeHapus);
            cout << "Node child setelah node " << nodePrev->isidata.namaMakanan << " berhasil dihapus!" << endl;
        }
        else
        {
            cout << "Node prev tidak valid!" << endl;
        }
    }
}

void findChildByID(listInduk &LInduk, string IDCari)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeBantuParent = LInduk.first;
        int indexParent = 1;
        int ketemu = false;
        while (nodeBantuParent != NULL)
        {
            NodeChild nodeBantuChild = nodeBantuParent->L_Anak.first;
            int indexChild = 1;
            while (nodeBantuChild != NULL)
            {
                if (nodeBantuChild->isidata.idMakanan == IDCari)
                {
                    cout << "Data ID child ditemukan pada list anak dari node parent " << nodeBantuParent->isidata.namaKategori << " pada posisi ke-" << indexChild << "!" << endl;
                    cout << "--- Data Child ---" << endl;
                    cout << "ID Child : " << nodeBantuChild->isidata.idMakanan << endl;
                    cout << "Posisi dalam list anak : posisi ke-" << indexChild << endl;
                    cout << "Nama Makanan : " << nodeBantuChild->isidata.namaMakanan << endl;
                    cout << "Harga : " << nodeBantuChild->isidata.harga << endl;
                    cout << "---------------------------" << endl;
                    cout << "--- Data Parent ---" << endl;
                    cout << "ID Parent : " << nodeBantuParent->isidata.idKategori << endl;
                    cout << "Posisi dalam list induk : posisi ke-" << indexParent << endl;
                    cout << "Nama kategori : " << nodeBantuParent->isidata.namaKategori << endl;
                    ketemu = true;
                    break;
                }
                else
                {
                    nodeBantuChild = nodeBantuChild->next;
                    indexChild++;
                }
            }
            if (ketemu)
            {
                break;
            }
            else
            {
                nodeBantuParent = nodeBantuParent->next;
                indexParent++;
            }
        }
        if (!ketemu)
        {
            cout << "Data ID child tidak ditemukan didalam list anak!" << endl;
        }
    }
}

void updateDataChildByID(listInduk &LInduk, string IDCari, string newNamaMakanan, float newHarga)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List Induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeBantuParent = LInduk.first;
        bool ketemu = false;
        // Loop Parent (karena child ada di dalam parent)
        while (nodeBantuParent != NULL)
        {
            NodeChild nodeBantuChild = nodeBantuParent->L_Anak.first;
            // Loop Child
            while (nodeBantuChild != NULL)
            {
                if (nodeBantuChild->isidata.idMakanan == IDCari)
                {
                    // Proses Update
                    nodeBantuChild->isidata.namaMakanan = newNamaMakanan;
                    nodeBantuChild->isidata.harga = newHarga;
                    cout << "Update Child Berhasil!" << endl;
                    cout << "Lokasi : Ada di dalam Parent " << nodeBantuParent->isidata.namaKategori << endl;
                    cout << "Node child dengan ID " << IDCari << " berhasil diupdate menjadi : " << endl;
                    cout << "Nama Makanan Baru  : " << newNamaMakanan << endl;
                    cout << "Harga Baru : " << newHarga << endl;
                    ketemu = true;
                    break; // Break loop child
                }
                else
                {
                    nodeBantuChild = nodeBantuChild->next;
                }
            }
            if (ketemu)
            {
                break; // Break loop parent jika sudah ketemu di dalam
            }
            else
            {
                nodeBantuParent = nodeBantuParent->next;
            }
        }
        if (!ketemu)
        {
            cout << "Child dengan ID " << IDCari << " tidak ditemukan di parent manapun." << endl;
        }
    }
}

// operasi print
void printStrukturMLL(listInduk &LInduk)
{
    if (isEmptyInduk(LInduk))
    {
        cout << "List induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeBantuParent = LInduk.first;
        int indexParent = 1;
        while (nodeBantuParent != NULL)
        {
            cout << "=== Parent " << indexParent << " ===" << endl;
            cout << "ID Kategori : " << nodeBantuParent->isidata.idKategori << endl;
            cout << "Nama Kategori : " << nodeBantuParent->isidata.namaKategori << endl;

            // print list anak dari node parentnya
            NodeChild nodeBantuChild = nodeBantuParent->L_Anak.first;
            if (nodeBantuChild == NULL)
            {
                cout << "  (tidak ada child)" << endl;
            }
            else
            {
                int indexChild = 1;
                while (nodeBantuChild != NULL)
                {
                    cout << "  - Child " << indexChild << " :" << endl;
                    cout << "      ID Makanan : " << nodeBantuChild->isidata.idMakanan << endl;
                    cout << "      Nama Makanan : " << nodeBantuChild->isidata.namaMakanan << endl;
                    cout << "      Harga : " << nodeBantuChild->isidata.harga << endl;
                    nodeBantuChild = nodeBantuChild->next;
                    indexChild++;
                }
            }
            cout << "---------------------------" << endl;
            nodeBantuParent = nodeBantuParent->next;
            indexParent++;
        }
    }
}

void printListInduk(listInduk &LInduk)
{
    if (isEmptyInduk(LInduk))
    {
        cout << "List induk Kosong!" << endl;
    }
    else
    {
        NodeParent nodeBantuParent = LInduk.first;
        int index = 1;
        while (nodeBantuParent != NULL)
        {
            cout << "=== Parent " << index << " ===" << endl;
            cout << "ID Kategori : " << nodeBantuParent->isidata.idKategori << endl;
            cout << "Nama Kategori : " << nodeBantuParent->isidata.namaKategori << endl;
            cout << "---------------------------" << endl;
            nodeBantuParent = nodeBantuParent->next;
            index++;
        }
    }
}

void printListAnak(listInduk &LInduk, NodeParent nodeInduk)
{
    if (isEmptyInduk(LInduk) == true || nodeInduk == NULL)
    {
        cout << "List induk kosong atau node induk tidak valid!" << endl;
    }
    else
    {
        NodeChild nodeBantuChild = nodeInduk->L_Anak.first;
        if (nodeBantuChild == NULL)
        {
            cout << "node parent " << nodeInduk->isidata.namaKategori << " tidak memiliki list anak!" << endl;
        }
        else
        {
            cout << "=== List Anak Node Parent " << nodeInduk->isidata.namaKategori << " ===" << endl;
            int index = 1;
            while (nodeBantuChild != NULL)
            {
                cout << "Child " << index << " :" << endl;
                cout << "ID Makanan : " << nodeBantuChild->isidata.idMakanan << endl;
                cout << "Nama Makanan : " << nodeBantuChild->isidata.namaMakanan << endl;
                cout << "Harga : " << nodeBantuChild->isidata.harga << endl;
                cout << "---------------------------" << endl;
                nodeBantuChild = nodeBantuChild->next;
                index++;
            }
        }
    }
}

// operasi hapus list
void hapusListInduk(listInduk &LInduk)
{
    NodeParent nodeBantu = LInduk.first;
    while (nodeBantu != NULL)
    {
        NodeParent nodeHapus = nodeBantu;
        nodeBantu = nodeBantu->next;
        // panggil prosedur hapusListAnak() untuk menghapus child-child nya
        hapusListAnak(nodeHapus->L_Anak);
        dealokasiNodeParent(nodeHapus);
    }
    LInduk.first = LInduk.last = NULL;
}

void hapusListAnak(listAnak &LAnak)
{
    NodeChild nodeBantu = LAnak.first;
    while (nodeBantu != NULL)
    {
        NodeChild nodeHapus = nodeBantu;
        nodeBantu = nodeBantu->next;
        dealokasiNodeChild(nodeHapus);
    }
    LAnak.first = LAnak.last = NULL;
}
```
## main.cpp
```C++
#include "mll.h"
#include <iostream>

using namespace std;

int main()
{
    // 1. Inisialisasi List
    listInduk L;
    createListInduk(L);
    cout << "=== MENU RESTORAN DIBUAT ===" << endl
         << endl;

    // 2. Membuat Data Parent (Kategori Makanan)
    // Kita simpan pointer-nya agar mudah memasukkan anak nanti
    NodeParent Kat1 = alokasiNodeParent("K01", "Makanan Berat");
    insertFirstParent(L, Kat1);

    NodeParent Kat2 = alokasiNodeParent("K02", "Minuman");
    insertAfterParent(L, Kat2, Kat1);

    NodeParent Kat3 = alokasiNodeParent("K03", "Dessert");
    insertLastParent(L, Kat3);

    cout << endl;

    // 3. Memasukkan Data Child (Menu Makanan) ke Kategori Tertentu

    // --> Isi Kategori Makanan Berat (K01)
    NodeChild Mkn1 = alokasiNodeChild("M01", "Nasi Goreng Spesial", 25000);
    insertFirstChild(Kat1->L_Anak, Mkn1);

    NodeChild Mkn2 = alokasiNodeChild("M02", "Ayam Bakar Madu", 30000);
    insertLastChild(Kat1->L_Anak, Mkn2);

    // --> Isi Kategori Minuman (K02)
    NodeChild Min1 = alokasiNodeChild("D01", "Es Teh Manis", 5000);
    insertLastChild(Kat2->L_Anak, Min1);

    NodeChild Min2 = alokasiNodeChild("D02", "Jus Alpukat", 15000);
    insertFirstChild(Kat2->L_Anak, Min2);

    // --> Isi Kategori Dessert (K03)
    NodeChild Des1 = alokasiNodeChild("S01", "Puding Coklat", 10000);
    insertLastChild(Kat3->L_Anak, Des1);
    cout << endl;

    cout << "=== TAMPILAN AWAL MENU ===" << endl;
    printStrukturMLL(L);
    cout << endl;

    // 4. Test Pencarian (Find)
    cout << "=== TEST PENCARIAN ===" << endl;
    findParentByID(L, "K02"); // Cari Kategori Minuman
    cout << "---------------------------" << endl;
    findChildByID(L, "M01"); // Cari Nasi Goreng
    cout << "---------------------------" << endl;
    findChildByID(L, "X99"); // Cari data ngawur (harus not found)
    cout << "---------------------------" << endl;
    cout << endl;

    // 5. Test Update Data
    cout << "=== TEST UPDATE ===" << endl;
    // Update Nama Kategori (Parent)
    // Mengubah "Dessert" menjadi "Makanan Penutup"
    updateDataParentByID(L, "K03", "Makanan Penutup");
    cout << "---------------------------" << endl;

    // Update Data Makanan (Child)
    // Mengubah "Nasi Goreng Spesial" jadi "Nasgor Gila", harga naik jadi 28000
    updateDataChildByID(L, "M01", "Nasgor Gila", 28000);
    cout << "---------------------------" << endl;

    cout << "\n=== SETELAH UPDATE ===" << endl;
    // Kita cek apakah data berubah
    printListInduk(L); // Cek nama kategori saja
    cout << endl;
    printListAnak(L, Kat1); // Cek list anak di kategori 1
    cout << endl;

    // 6. Test Penghapusan (Delete)
    cout << "=== TEST DELETE ===" << endl;

    // Hapus Child: Hapus Jus Alpukat (D02) dari Minuman
    cout << "> Menghapus Child D02..." << endl;
    deleteFirstChild(Kat2->L_Anak);

    // Hapus Parent: Hapus Kategori Dessert/Makanan Penutup (K03)
    // DeleteLastParent akan menghapus elemen terakhir (K03)
    cout << "> Menghapus Parent Terakhir (K03)..." << endl;
    deleteLastParent(L);

    cout << "\n=== TAMPILAN AKHIR MENU ===" << endl;
    printStrukturMLL(L);

    return 0;
}
```

## Penjelasan Kode
Program ini membuat *Multi Linked List* (MLL) untuk menu restoran, dengan kategori makanan sebagai *parent* dan menu makanan sebagai *child*. Di `mll.h`, `nodeParent` menyimpan data kategori (`idKategori`, `namaKategori`), pointer `next` dan `prev`, serta `L_Anak` yaitu list anak miliknya sendiri. `nodeChild` menyimpan data makanan (`idMakanan`, `namaMakanan`, `harga`) beserta `next` dan `prev`. Kedua list berbentuk *doubly linked list* dengan pointer `first` dan `last`, dan list dianggap kosong jika `first = NULL`.

Di `mll.cpp`, `alokasiNodeParent()` dan `alokasiNodeChild()` membuat *node* baru, dan *node parent* langsung dibekali list anak kosong lewat `createListAnak()`. Operasi *insert* (`insertFirst`, `insertLast`, `insertAfter`) tersedia untuk *parent* dan *child* dengan konsep yang sama. Untuk *child*, penyisipan dilakukan pada `L_Anak` milik *parent* yang dituju, sehingga *parent* harus sudah ada lebih dulu. Operasi *delete* (`deleteFirst`, `deleteLast`, `deleteAfter`) menangani kasus satu elemen dengan mengosongkan `first` dan `last`. Pada *parent*, `hapusListAnak()` dipanggil sebelum *node* di-dealokasi agar seluruh *child*-nya ikut terhapus dan tidak tertinggal di memori. `findParentByID()` menelusuri list induk, sedangkan `findChildByID()` menelusuri setiap *parent* beserta list anaknya dengan dua `while` bersarang, lalu menampilkan data *child*, posisinya, dan *parent* pemiliknya. `updateDataParentByID()` dan `updateDataChildByID()` mencari data dengan cara yang sama lalu mengganti nama (dan harga untuk *child*). `printStrukturMLL()` menampilkan semua *parent* beserta *child*-nya, `printListInduk()` hanya *parent*, dan `printListAnak()` hanya *child* dari satu *parent*. `hapusListInduk()` menghapus seluruh list beserta semua anaknya.

Di `main()`, tiga kategori dibuat (Makanan Berat, Minuman, Dessert) dengan `insertFirstParent`, `insertAfterParent`, dan `insertLastParent`, lalu lima menu dimasukkan ke kategori masing-masing. Setelah struktur awal ditampilkan, program menguji pencarian (termasuk ID `X99` yang tidak ada), *update* (K03 menjadi "Makanan Penutup" dan M01 menjadi "Nasgor Gila" seharga 28000), serta *delete* (*child* pertama pada Minuman dan *parent* terakhir K03 beserta anaknya). Terakhir, struktur akhir ditampilkan.

## Unguided 1

### 1. Perhatikan program 46 multilist.h, buat multilist.cpp untuk implementasi semua fungsi pada multilist.h. Buat main.cpp untuk pemanggilan fungsi-fungsi tersebut.

## multilist.h
```C++
#ifndef MULTILIST_H_INCLUDED
#define MULTILIST_H_INCLUDED

#include <iostream>
#include <cstddef>
using namespace std;

#define Nil NULL
typedef bool boolean;
typedef int infotypeanak;
typedef int infotypeinduk;

typedef struct elemen_list_induk *address;
typedef struct elemen_list_anak *address_anak;

struct elemen_list_anak {
    infotypeanak info;
    address_anak next;
    address_anak prev;
};

struct listanak {
    address_anak first;
    address_anak last;
};

struct elemen_list_induk {
    infotypeinduk info;
    listanak lanak;
    address next;
    address prev;
};

struct listinduk {
    address first;
    address last;
};

boolean ListEmpty(listinduk L);
boolean ListEmptyAnak(listanak L);

void CreateList(listinduk &L);
void CreateListAnak(listanak &L);

address alokasi(infotypeinduk P);
address_anak alokasiAnak(infotypeanak P);
void dealokasi(address P);
void dealokasiAnak(address_anak P);

address findElm(listinduk L, infotypeinduk X);
address_anak findElm(listanak Lanak, infotypeanak X);
boolean fFindElm(listinduk L, address P);
boolean fFindElmanak(listanak Lanak, address_anak P);
address findBefore(listinduk L, address P);
address_anak findBeforeAnak(listanak Lanak, infotypeinduk X, address_anak P);

void insertFirst(listinduk &L, address P);
void insertAfter(listinduk &L, address P, address Prec);
void insertLast(listinduk &L, address P);
void insertFirstAnak(listanak &L, address_anak P);
void insertAfterAnak(listanak &L, address_anak P, address_anak Prec);
void insertLastAnak(listanak &L, address_anak P);

void delFirst(listinduk &L, address &P);
void delLast(listinduk &L, address &P);
void delAfter(listinduk &L, address &P, address Prec);
void delP(listinduk &L, infotypeinduk X);
void delFirstAnak(listanak &L, address_anak &P);
void delLastAnak(listanak &L, address_anak &P);
void delAfterAnak(listanak &L, address_anak &P, address_anak Prec);
void delPAnak(listanak &L, infotypeanak X);

void printInfo(listinduk L);
int nbList(listinduk L);
void printInfoAnak(listanak Lanak);
int nbListAnak(listanak Lanak);

void delAll(listinduk &L);
void delAllAnak(listanak &L);

#endif
```
## multilist.cpp
```C++
#include "multilist.h"

boolean ListEmpty(listinduk L) { return L.first == Nil; }
boolean ListEmptyAnak(listanak L) { return L.first == Nil; }

void CreateList(listinduk &L) { L.first = Nil; L.last = Nil; }
void CreateListAnak(listanak &L) { L.first = Nil; L.last = Nil; }

address alokasi(infotypeinduk P) {
    address Q = new elemen_list_induk;
    if (Q != Nil) {
        Q->info = P;
        Q->next = Nil;
        Q->prev = Nil;
        CreateListAnak(Q->lanak);
    }
    return Q;
}

address_anak alokasiAnak(infotypeanak P) {
    address_anak Q = new elemen_list_anak;
    if (Q != Nil) {
        Q->info = P;
        Q->next = Nil;
        Q->prev = Nil;
    }
    return Q;
}

void dealokasi(address P) { delete P; }
void dealokasiAnak(address_anak P) { delete P; }

address findElm(listinduk L, infotypeinduk X) {
    address P = L.first;
    while (P != Nil) {
        if (P->info == X) return P;
        P = P->next;
    }
    return Nil;
}

address_anak findElm(listanak Lanak, infotypeanak X) {
    address_anak P = Lanak.first;
    while (P != Nil) {
        if (P->info == X) return P;
        P = P->next;
    }
    return Nil;
}

boolean fFindElm(listinduk L, address P) {
    address Q = L.first;
    while (Q != Nil) {
        if (Q == P) return true;
        Q = Q->next;
    }
    return false;
}

boolean fFindElmanak(listanak Lanak, address_anak P) {
    address_anak Q = Lanak.first;
    while (Q != Nil) {
        if (Q == P) return true;
        Q = Q->next;
    }
    return false;
}

address findBefore(listinduk L, address P) {
    if (!fFindElm(L, P)) return Nil;
    return P->prev;
}

/* Jika P tidak Nil: kembalikan elemen sebelum P (P harus ada di list).
   Jika P Nil: cari elemen dengan info == X, kembalikan elemen sebelumnya. */
address_anak findBeforeAnak(listanak Lanak, infotypeinduk X, address_anak P) {
    if (P == Nil) P = findElm(Lanak, X);
    if (P == Nil || !fFindElmanak(Lanak, P)) return Nil;
    return P->prev;
}

void insertFirst(listinduk &L, address P) {
    if (ListEmpty(L)) {
        L.first = P;
        L.last = P;
    } else {
        P->next = L.first;
        L.first->prev = P;
        L.first = P;
    }
}

void insertAfter(listinduk &L, address P, address Prec) {
    if (Prec == Nil) return;
    if (Prec == L.last) {
        insertLast(L, P);
    } else {
        P->next = Prec->next;
        P->prev = Prec;
        Prec->next->prev = P;
        Prec->next = P;
    }
}

void insertLast(listinduk &L, address P) {
    if (ListEmpty(L)) {
        L.first = P;
        L.last = P;
    } else {
        P->prev = L.last;
        L.last->next = P;
        L.last = P;
    }
}

void insertFirstAnak(listanak &L, address_anak P) {
    if (ListEmptyAnak(L)) {
        L.first = P;
        L.last = P;
    } else {
        P->next = L.first;
        L.first->prev = P;
        L.first = P;
    }
}

void insertAfterAnak(listanak &L, address_anak P, address_anak Prec) {
    if (Prec == Nil) return;
    if (Prec == L.last) {
        insertLastAnak(L, P);
    } else {
        P->next = Prec->next;
        P->prev = Prec;
        Prec->next->prev = P;
        Prec->next = P;
    }
}

void insertLastAnak(listanak &L, address_anak P) {
    if (ListEmptyAnak(L)) {
        L.first = P;
        L.last = P;
    } else {
        P->prev = L.last;
        L.last->next = P;
        L.last = P;
    }
}

void delFirst(listinduk &L, address &P) {
    P = L.first;
    if (P == Nil) return;
    if (L.first == L.last) {
        L.first = Nil;
        L.last = Nil;
    } else {
        L.first = P->next;
        L.first->prev = Nil;
        P->next = Nil;
    }
}

void delLast(listinduk &L, address &P) {
    P = L.last;
    if (P == Nil) return;
    if (L.first == L.last) {
        L.first = Nil;
        L.last = Nil;
    } else {
        L.last = P->prev;
        L.last->next = Nil;
        P->prev = Nil;
    }
}

void delAfter(listinduk &L, address &P, address Prec) {
    P = Nil;
    if (Prec == Nil || Prec->next == Nil) return;
    if (Prec->next == L.last) {
        delLast(L, P);
    } else {
        P = Prec->next;
        Prec->next = P->next;
        P->next->prev = Prec;
        P->next = Nil;
        P->prev = Nil;
    }
}

/* hapus induk berinfo X beserta SEMUA anaknya */
void delP(listinduk &L, infotypeinduk X) {
    address P = findElm(L, X);
    if (P == Nil) return;
    address D;
    if (P == L.first) {
        delFirst(L, D);
    } else if (P == L.last) {
        delLast(L, D);
    } else {
        delAfter(L, D, P->prev);
    }
    delAllAnak(D->lanak);
    dealokasi(D);
}

void delFirstAnak(listanak &L, address_anak &P) {
    P = L.first;
    if (P == Nil) return;
    if (L.first == L.last) {
        L.first = Nil;
        L.last = Nil;
    } else {
        L.first = P->next;
        L.first->prev = Nil;
        P->next = Nil;
    }
}

void delLastAnak(listanak &L, address_anak &P) {
    P = L.last;
    if (P == Nil) return;
    if (L.first == L.last) {
        L.first = Nil;
        L.last = Nil;
    } else {
        L.last = P->prev;
        L.last->next = Nil;
        P->prev = Nil;
    }
}

void delAfterAnak(listanak &L, address_anak &P, address_anak Prec) {
    P = Nil;
    if (Prec == Nil || Prec->next == Nil) return;
    if (Prec->next == L.last) {
        delLastAnak(L, P);
    } else {
        P = Prec->next;
        Prec->next = P->next;
        P->next->prev = Prec;
        P->next = Nil;
        P->prev = Nil;
    }
}

void delPAnak(listanak &L, infotypeanak X) {
    address_anak P = findElm(L, X);
    if (P == Nil) return;
    address_anak D;
    if (P == L.first) {
        delFirstAnak(L, D);
    } else if (P == L.last) {
        delLastAnak(L, D);
    } else {
        delAfterAnak(L, D, P->prev);
    }
    dealokasiAnak(D);
}

void printInfo(listinduk L) {
    if (ListEmpty(L)) {
        cout << "(list pegawai kosong)" << endl;
        return;
    }
    address P = L.first;
    while (P != Nil) {
        cout << "Pegawai " << P->info << " -> ";
        printInfoAnak(P->lanak);
        P = P->next;
    }
}

int nbList(listinduk L) {
    int n = 0;
    address P = L.first;
    while (P != Nil) { n++; P = P->next; }
    return n;
}

void printInfoAnak(listanak Lanak) {
    if (ListEmptyAnak(Lanak)) {
        cout << "(tidak punya anak)" << endl;
        return;
    }
    address_anak P = Lanak.first;
    while (P != Nil) {
        cout << "[anak " << P->info << "] ";
        P = P->next;
    }
    cout << endl;
}

int nbListAnak(listanak Lanak) {
    int n = 0;
    address_anak P = Lanak.first;
    while (P != Nil) { n++; P = P->next; }
    return n;
}

void delAllAnak(listanak &L) {
    address_anak P;
    while (!ListEmptyAnak(L)) {
        delFirstAnak(L, P);
        dealokasiAnak(P);
    }
}

void delAll(listinduk &L) {
    address P;
    while (!ListEmpty(L)) {
        delFirst(L, P);
        delAllAnak(P->lanak);
        dealokasi(P);
    }
}
```
## main.cpp
```C++
#include "multilist.h"

/* Insert anak: induk harus dicari dulu, lalu anak ditaruh di akhir list anak */
void tambahAnak(listinduk &L, infotypeinduk idInduk, infotypeanak infoAnak) {
    address induk = findElm(L, idInduk);
    if (induk == Nil) {
        cout << "Pegawai " << idInduk << " tidak ditemukan!" << endl;
        return;
    }
    insertLastAnak(induk->lanak, alokasiAnak(infoAnak));
}

int main() {
    listinduk L;
    CreateList(L);

    cout << "1. Insert induk (pegawai 1, 2, 3)" << endl;
    insertLast(L, alokasi(1));
    insertLast(L, alokasi(2));
    insertLast(L, alokasi(3));

    cout << "2. Insert anak" << endl;
    tambahAnak(L, 1, 11);
    tambahAnak(L, 1, 12);
    tambahAnak(L, 1, 13);
    tambahAnak(L, 3, 31);
    tambahAnak(L, 3, 32);
    tambahAnak(L, 9, 99);
    printInfo(L);
    cout << "Jumlah pegawai       : " << nbList(L) << endl;
    cout << "Jumlah anak pegawai 1: " << nbListAnak(findElm(L, 1)->lanak) << endl;

    cout << endl << "3. Delete anak terakhir pegawai 1" << endl;
    address_anak A;
    delLastAnak(findElm(L, 1)->lanak, A);
    cout << "Anak yang dihapus: " << A->info << endl;
    dealokasiAnak(A);
    printInfo(L);

    cout << endl << "4. Delete anak 31 milik pegawai 3 (delPAnak)" << endl;
    delPAnak(findElm(L, 3)->lanak, 31);
    printInfo(L);

    cout << endl << "5. Cari elemen" << endl;
    cout << "Pegawai 2 " << (findElm(L, 2) != Nil ? "ada" : "tidak ada") << endl;
    cout << "Pegawai 7 " << (findElm(L, 7) != Nil ? "ada" : "tidak ada") << endl;
    cout << "Anak 12 di pegawai 1 "
         << (findElm(findElm(L, 1)->lanak, 12) != Nil ? "ada" : "tidak ada") << endl;

    cout << endl << "6. Delete induk pegawai 1 (anaknya ikut terhapus)" << endl;
    delP(L, 1);
    printInfo(L);

    cout << endl << "7. Delete semua" << endl;
    delAll(L);
    printInfo(L);
    return 0;
}
```

##### Output 1

![Screenshot Output unguided 1_1](https://github.com/hass4ndonnydarmawan/109082500030_Hassan-Donny-Darmawan_SDT/blob/main/modul13/output/soal1.png)

## Penjelasan Kode
Program ini membuat *Multi Linked List* dengan pegawai sebagai *parent* (induk) dan anak pegawai sebagai *child* (anak). Di `multilist.h`, `elemen_list_induk` menyimpan `info`, `lanak` (list anak miliknya sendiri), serta pointer `next` dan `prev`. `elemen_list_anak` menyimpan `info`, `next`, dan `prev`. `listinduk` dan `listanak` sama-sama memiliki pointer `first` dan `last`, sehingga keduanya berbentuk *doubly linked list*. List kosong jika `first = Nil`, dengan `Nil` didefinisikan sebagai `NULL` dan `boolean` sebagai `bool`.

Di `multilist.cpp`, `alokasi()` membuat elemen induk dan langsung memanggil `CreateListAnak()` agar setiap induk punya list anak yang kosong. `alokasiAnak()` membuat elemen anak. `findElm()` ada dua versi (induk dan anak) yang menelusuri list dengan `while` dan mengembalikan alamat elemen berinfo `X`, atau `Nil` jika tidak ada. Operasi *insert* (`insertFirst`, `insertAfter`, `insertLast`) menangani kasus list kosong, dan `insertAfter` memanggil `insertLast` jika `Prec` adalah elemen terakhir. Operasi *delete* (`delFirst`, `delLast`, `delAfter`) melepas elemen dari list lalu menyimpan alamatnya di `P`, dengan kasus satu elemen ditangani dengan mengosongkan `first` dan `last`. Versi anak (`insertLastAnak`, `delLastAnak`, dan seterusnya) bekerja dengan cara yang sama pada `lanak`. `delP()` mencari induk berinfo `X`, melepasnya dari list, menghapus semua anaknya lewat `delAllAnak()`, lalu men-dealokasi induknya, sehingga tidak ada anak yang tertinggal di memori. `delPAnak()` menghapus satu anak berinfo `X`. `printInfo()` menampilkan setiap induk beserta anak-anaknya, `nbList()` dan `nbListAnak()` menghitung jumlah elemen, dan `delAll()` menghapus seluruh induk beserta semua anaknya.

Di `main()`, fungsi `tambahAnak()` mencari induk dengan `findElm()` terlebih dahulu, lalu memasukkan anak ke akhir `lanak` milik induk tersebut dengan `insertLastAnak()`. Jika induk tidak ditemukan, muncul pesan bahwa pegawai tidak ada. Program membuat tiga pegawai (1, 2, 3), lalu menambahkan anak 11, 12, 13 ke pegawai 1 dan anak 31, 32 ke pegawai 3. Percobaan menambah anak ke pegawai 9 sengaja dibuat gagal karena pegawai 9 tidak ada. Setelah struktur ditampilkan, program menguji *delete* anak terakhir pegawai 1 dengan `delLastAnak()`, *delete* anak 31 dengan `delPAnak()`, dan pencarian induk maupun anak. Berikutnya `delP()` menghapus pegawai 1 beserta anaknya, dan `delAll()` mengosongkan seluruh list di akhir program.
````
````
## Unguided 2

### 1. Buatlah ADT Multi Linked list sebagai berikut di dalam file “circularlist.h”:

## circularlist.h
```C++
#ifndef CIRCULARLIST_H_INCLUDED
#define CIRCULARLIST_H_INCLUDED

#include <iostream>
#include <string>
#include <cstddef>
using namespace std;

#define Nil NULL

struct mahasiswa {
    string nama;
    string nim;
    char jenis_kelamin;
    float ipk;
};
typedef mahasiswa infotype;

typedef struct ElmList *address;
struct ElmList {
    infotype info;
    address next;
};

struct List {
    address First;
};

void CreateList(List &L);
address alokasi(infotype x);
void dealokasi(address &P);

void insertFirst(List &L, address P);
void insertAfter(List &L, address Prec, address P);
void insertLast(List &L, address P);

void deleteFirst(List &L, address &P);
void deleteAfter(List &L, address Prec, address &P);
void deleteLast(List &L, address &P);

address findElm(List L, infotype x);
void printInfo(List L);

#endif
```
## circularlist.cpp
```C++
#include "circularlist.h"

void CreateList(List &L) {
    L.First = Nil;
}

address alokasi(infotype x) {
    address P = new ElmList;
    if (P != Nil) {
        P->info = x;
        P->next = Nil;
    }
    return P;
}

void dealokasi(address &P) {
    delete P;
    P = Nil;
}

void insertFirst(List &L, address P) {
    if (L.First == Nil) {
        L.First = P;
        P->next = P;
    } else {
        address last = L.First;
        while (last->next != L.First) last = last->next;
        P->next = L.First;
        last->next = P;
        L.First = P;
    }
}

void insertAfter(List &L, address Prec, address P) {
    if (Prec == Nil) return;
    P->next = Prec->next;
    Prec->next = P;
}

void insertLast(List &L, address P) {
    if (L.First == Nil) {
        insertFirst(L, P);
    } else {
        address last = L.First;
        while (last->next != L.First) last = last->next;
        last->next = P;
        P->next = L.First;
    }
}

void deleteFirst(List &L, address &P) {
    P = Nil;
    if (L.First == Nil) return;
    P = L.First;
    if (P->next == P) {
        L.First = Nil;
    } else {
        address last = L.First;
        while (last->next != L.First) last = last->next;
        L.First = P->next;
        last->next = L.First;
    }
    P->next = Nil;
}

void deleteAfter(List &L, address Prec, address &P) {
    P = Nil;
    if (Prec == Nil || Prec->next == Prec) return;
    P = Prec->next;
    if (P == L.First) {
        deleteFirst(L, P);
        return;
    }
    Prec->next = P->next;
    P->next = Nil;
}

void deleteLast(List &L, address &P) {
    P = Nil;
    if (L.First == Nil) return;
    if (L.First->next == L.First) {
        deleteFirst(L, P);
        return;
    }
    address Q = L.First;
    while (Q->next->next != L.First) Q = Q->next;
    P = Q->next;
    Q->next = L.First;
    P->next = Nil;
}

address findElm(List L, infotype x) {
    if (L.First == Nil) return Nil;
    address P = L.First;
    do {
        if (P->info.nim == x.nim) return P;
        P = P->next;
    } while (P != L.First);
    return Nil;
}

void printInfo(List L) {
    if (L.First == Nil) {
        cout << "(list kosong)" << endl;
        return;
    }
    address P = L.First;
    do {
        cout << "Nama : " << P->info.nama << endl;
        cout << "NIM  : " << P->info.nim << endl;
        cout << "L/P  : " << P->info.jenis_kelamin << endl;
        cout << "IPK  : " << P->info.ipk << endl;
        cout << endl;
        P = P->next;
    } while (P != L.First);
}
```
## main.cpp
```C++
#include "circularlist.h"

address createData(string nama, string nim, char jenis_kelamin, float ipk) {
    infotype x;
    address P;
    x.nama = nama;
    x.nim = nim;
    x.jenis_kelamin = jenis_kelamin;
    x.ipk = ipk;
    P = alokasi(x);
    return P;
}

int main() {
    List L;
    address P1 = Nil;
    address P2 = Nil;
    infotype x;
    CreateList(L);

    cout << "coba insert first, last, dan after" << endl;
    P1 = createData("Danu", "04", 'l', 4.0);
    insertFirst(L, P1);
    P1 = createData("Fahmi", "06", 'l', 3.45);
    insertLast(L, P1);
    P1 = createData("Bobi", "02", 'l', 3.71);
    insertFirst(L, P1);
    P1 = createData("Ali", "01", 'l', 3.3);
    insertFirst(L, P1);
    P1 = createData("Gita", "07", 'p', 3.75);
    insertLast(L, P1);

    x.nim = "02";
    P1 = findElm(L, x);
    P2 = createData("Cindi", "03", 'p', 3.5);
    insertAfter(L, P1, P2);

    x.nim = "07";
    P1 = findElm(L, x);
    P2 = createData("Hilmi", "08", 'p', 3.3);
    insertAfter(L, P1, P2);

    x.nim = "04";
    P1 = findElm(L, x);
    P2 = createData("Eli", "05", 'p', 3.4);
    insertAfter(L, P1, P2);

    printInfo(L);

    address D;
    cout << "deleteFirst" << endl;
    deleteFirst(L, D);
    cout << "Dihapus: " << D->info.nama << endl << endl;
    dealokasi(D);

    cout << "deleteLast" << endl;
    deleteLast(L, D);
    cout << "Dihapus: " << D->info.nama << endl << endl;
    dealokasi(D);

    cout << "deleteAfter (setelah NIM 03)" << endl;
    x.nim = "03";
    P1 = findElm(L, x);
    deleteAfter(L, P1, D);
    cout << "Dihapus: " << D->info.nama << endl << endl;
    dealokasi(D);

    cout << "findElm NIM 99" << endl;
    x.nim = "99";
    cout << (findElm(L, x) == Nil ? "Tidak ditemukan (Nil)" : "Ditemukan") << endl << endl;

    cout << "isi list sekarang" << endl;
    printInfo(L);
    return 0;
}
```

##### Output 

![Screenshot Output unguided 1_1](https://github.com/hass4ndonnydarmawan/109082500030_Hassan-Donny-Darmawan_SDT/blob/main/modul13/output/21.png)
![Screenshot Output unguided 1_1](https://github.com/hass4ndonnydarmawan/109082500030_Hassan-Donny-Darmawan_SDT/blob/main/modul13/output/22.png)

## Penjelasan Kode
Program ini membuat *Circular Linked List* untuk menyimpan data mahasiswa. Di `circularlist.h`, `mahasiswa` menyimpan `nama`, `nim`, `jenis_kelamin`, dan `ipk`, lalu didefinisikan sebagai `infotype`. `ElmList` menyimpan `info` dan satu pointer `next`, sedangkan `List` hanya memiliki pointer `First`. List kosong jika `First = Nil`. Pada list yang berisi, elemen terakhir menunjuk kembali ke `First`, sehingga tidak ada pointer `next` yang bernilai `Nil`.

Di `circularlist.cpp`, `alokasi()` membuat elemen baru dengan `next = Nil`, dan `dealokasi()` mengembalikan memori sekaligus mengisi `P` dengan `Nil`. `insertFirst()` menangani dua kasus. Jika list kosong, elemen baru menjadi `First` dan `next`-nya menunjuk dirinya sendiri. Jika tidak, program mencari elemen terakhir dengan `while (last->next != L.First)`, lalu elemen terakhir diarahkan ke elemen baru dan `First` dipindah ke elemen baru. `insertLast()` mencari elemen terakhir dengan cara yang sama, lalu menyambungkan elemen baru dan mengarahkan `next`-nya ke `First`. `insertAfter()` menyisipkan `P` tepat setelah `Prec`. `deleteFirst()` mengosongkan list jika hanya ada satu elemen. Jika lebih, `First` dipindah ke elemen berikutnya dan elemen terakhir diarahkan ke `First` yang baru. `deleteLast()` mencari elemen sebelum elemen terakhir dengan `Q->next->next != L.First`, lalu memutus elemen terakhir dari list. `deleteAfter()` menghapus `Prec->next`, dan jika yang dihapus adalah elemen pertama maka dialihkan ke `deleteFirst()`. `findElm()` membandingkan `nim` dengan `do-while` yang berhenti saat kembali ke `First`, lalu mengembalikan alamat elemen, atau `Nil` jika tidak ditemukan. `printInfo()` menampilkan semua data dengan `do-while` dengan syarat berhenti yang sama.

Di `main.cpp`, `createData()` mengisi `infotype` dari parameter lalu memanggil `alokasi()`. Program menambahkan Danu, Fahmi, Bobi, Ali, dan Gita dengan `insertFirst` dan `insertLast`. Setelah itu `findElm()` mencari NIM tertentu untuk dijadikan `Prec`, lalu Cindi disisipkan setelah Bobi, Hilmi setelah Gita, dan Eli setelah Danu dengan `insertAfter`. Hasilnya terurut berdasarkan NIM, dari Ali (01) sampai Hilmi (08). Program lalu menguji `deleteFirst` (Ali), `deleteLast` (Hilmi), dan `deleteAfter` setelah NIM 03 (Danu). Pencarian NIM 99 mengembalikan `Nil`, dan `printInfo()` menampilkan sisa data di akhir program.
````

````
## Kesimpulan

Berdasarkan praktikum yang telah dilakukan, dapat disimpulkan bahwa *Multi Linked List* adalah kumpulan *list* yang saling berhubungan, di mana setiap elemen pada *list* induk memiliki *list* anak sendiri. Pada program pegawai, `elemen_list_induk` menyimpan `lanak` yaitu *list* anak miliknya, sehingga satu *list* induk dapat mengelola banyak *list* anak sekaligus. Karena anak selalu menempel pada induknya, penambahan atau penghapusan anak harus diawali dengan mencari induknya menggunakan `findElm()`. Hal ini terlihat pada `tambahAnak()`, di mana percobaan menambah anak ke pegawai 9 gagal karena pegawai tersebut tidak ada.

Penghapusan induk harus diikuti penghapusan seluruh anaknya. Pada program, `delP()` memanggil `delAllAnak()` sebelum induk di-dealokasi, sehingga saat pegawai 1 dihapus, anak 11 dan 12 ikut terhapus dan tidak tertinggal di memori. Operasi *insert* dan *delete* pada induk maupun anak tetap mengikuti konsep *doubly linked list*, dengan kasus khusus pada *list* kosong dan *list* yang hanya berisi satu elemen, yaitu `first` dan `last` harus diubah bersamaan.

Pada *Circular Linked List*, elemen terakhir menunjuk kembali ke elemen pertama, sehingga tidak ada pointer `next` yang bernilai `Nil` selama *list* berisi. Akibatnya, penelusuran tidak lagi berhenti pada `Nil`, melainkan ketika kembali ke `First`, dan itu sebabnya `findElm()` serta `printInfo()` memakai `do-while`. Perbedaan penanganan kasus pada operasi utamanya adalah sebagai berikut:

| Operasi | Penanganan pada *Circular List* |
|---------|---------------------------------|
| `insertFirst` | *List* kosong: `next` elemen baru menunjuk dirinya sendiri. Jika tidak kosong: elemen terakhir diarahkan ke elemen baru, lalu `First` dipindah |
| `insertLast` | Elemen terakhir dicari dahulu, lalu `next` elemen baru diarahkan ke `First` |
| `deleteFirst` | Satu elemen: `First` menjadi `Nil`. Lebih dari satu: `First` dipindah dan elemen terakhir diarahkan ke `First` yang baru |
| `deleteLast` | Dicari elemen sebelum terakhir (`Q->next->next != L.First`), lalu diarahkan ke `First` |

Hasil program menunjukkan bahwa delapan data mahasiswa yang dimasukkan dengan `insertFirst`, `insertLast`, dan `insertAfter` tersusun terurut dari NIM 01 sampai 08. Setelah `deleteFirst` (Ali), `deleteLast` (Hilmi), dan `deleteAfter` (Danu), tersisa lima data dan *list* tetap berbentuk melingkar. Pencarian NIM 99 mengembalikan `Nil`, yang menandakan data tidak ditemukan.

## Referensi

[1] Modul Praktikum Struktur Data — Modul 13: Multi Linked List, Fakultas Informatika, Telkom University.
<br>[2] Cormen, T. H., Leiserson, C. E., Rivest, R. L., & Stein, C. (2009). *Introduction to Algorithms* (3rd ed.). MIT Press.
<br>[3] Weiss, M. A. (2013). *Data Structures and Algorithm Analysis in C++* (4th ed.). Pearson.
<br>[4] Drozdek, A. (2013). *Data Structures and Algorithms in C++* (4th ed.). Cengage Learning.
<br>[5] Stroustrup, B. (2013). *The C++ Programming Language* (4th ed.). Addison-Wesley.
<br>[6] cplusplus.com. *Data Structures (struct)*. https://cplusplus.com/doc/tutorial/structures/
<br>[7] cplusplus.com. *Pointers*. https://cplusplus.com/doc/tutorial/pointers/
<br>[8] cplusplus.com. *Functions*. https://cplusplus.com/doc/tutorial/functions/