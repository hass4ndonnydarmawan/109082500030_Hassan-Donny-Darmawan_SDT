# <h1 align="center">Laporan Praktikum Modul 8 - QUEUE</h1>

<p align="center">Hassan Donny Darmawan - 109082500030</p>

## Dasar Teori

Bagian ini membahas konsep dasar yang digunakan dalam praktikum, mulai dari pengertian *queue*, struktur ADT *queue* dalam file `.h` dan `.cpp`, operasi dasar *enqueue* dan *dequeue*, hingga representasi *queue* menggunakan tabel (*array*) beserta tiga alternatif mekanismenya yang digunakan pada latihan.

---

### A. Queue<br/>

Sub-bagian ini membahas pengertian *queue*, komponen penyusunnya, dan cara deklarasi struktur datanya.

#### 1. Pengertian Queue

*Queue* (antrean) adalah salah satu bentuk struktur data yang prinsip operasinya seperti antrean, misalnya antrean pada loket pembelian tiket kereta api. Orang yang pertama kali masuk ke dalam antrean akan dilayani terlebih dahulu, sedangkan orang yang terakhir masuk akan dilayani paling akhir. Prinsip ini disebut FIFO (*First In First Out*), yaitu elemen yang pertama masuk akan diakses terlebih dahulu. Implementasi *queue* dalam C++ dapat menggunakan tipe data *array* maupun *linked list*.

#### 2. Komponen Queue

Komponen pada *queue* pada dasarnya sama dengan komponen pada *singly linked list*, hanya saja proses penghapusan dan penyisipan dibatasi pada ujung tertentu. Komponen-komponennya adalah:
- `Head`, yaitu *pointer* pada *queue* yang menunjuk ke elemen paling depan. Penghapusan elemen selalu dilakukan pada bagian ini.
- `Tail`, yaitu *pointer* pada *queue* yang menunjuk ke elemen paling belakang. Penyisipan elemen selalu dilakukan pada bagian ini.
- `info`, yaitu data yang disimpan pada setiap elemen.
- `next`, yaitu *pointer* pada elemen yang menunjuk ke elemen di belakangnya.

Pada kondisi kosong, `Head` dan `Tail` bernilai `Nil`. Pada *queue* yang hanya berisi satu elemen, `Head` dan `Tail` menunjuk ke elemen yang sama.

#### 3. Deklarasi Struktur Data

Struktur data *queue* dideklarasikan dengan `typedef` untuk tipe data informasi (`infotype`) dan `typedef struct elmQueue *address;` agar `address` menjadi *pointer* ke `elmQueue`. Kemudian dibuat `struct elmQueue` yang berisi `info` bertipe `infotype` dan `next` bertipe `address`, serta `struct queue` yang berisi `address head` dan `address tail`. Deklarasi dilengkapi dengan `#ifndef`, `#define`, dan `#endif` agar file *header* tidak ter-*include* berulang kali. Tipe `address` sama dengan tipe elemen pada *list* lainnya.

### B. ADT Queue<br/>

Sub-bagian ini membahas cara fungsi dasar *queue* disusun sebagai ADT dalam file `.h` dan `.cpp`.

#### 1. Pembagian File ADT

Seperti pada model *list* yang lain, semua fungsi dasar pada *queue* merupakan bagian dari ADT. Pada bahasa pemrograman C++, ADT tersebut disimpan dalam dua jenis file, yaitu file `queue.h` yang berisi deklarasi tipe data dan *prototype* fungsi, serta file `queue.cpp` yang berisi realisasi dari fungsi-fungsi tersebut. Fungsi `main()` ditulis pada file terpisah, yaitu `main.cpp`.

#### 2. Primitif dalam Queue

Primitif pada *queue* pada dasarnya sama dengan primitif pada *list* lainnya. Primitif yang digunakan adalah:
- `createQueue(Q)`, yaitu prosedur yang membentuk *queue* kosong.
- `isEmpty(Q)`, yaitu fungsi yang memeriksa apakah *queue* kosong.
- `isFull(Q)`, yaitu fungsi yang memeriksa apakah *queue* penuh (pada representasi tabel).
- `alokasi(x)`, yaitu fungsi yang membuat elemen baru berisi `x` dan mengembalikan alamatnya.
- `dealokasi(P)`, yaitu prosedur yang mengembalikan memori yang digunakan `P` ke sistem.
- Fungsi-fungsi pencarian dan fungsi primitif lainnya.

### C. Penambahan Elemen (Enqueue)<br/>

Sub-bagian ini membahas operasi penyisipan elemen ke dalam *queue*. Operasi penyisipan selalu dilakukan pada bagian belakang (*tail*).

#### 1. Enqueue pada Representasi Pointer

Pada representasi *pointer*, elemen `P` harus sudah dialokasikan sebelum disisipkan, yaitu dengan `P = alokasi(X);` lalu `P->next = Nil;`. Setelah itu, `enqueue(P)` menyisipkan elemen beralamat `P` pada bagian belakang *queue*. Operasi ini sama dengan *insert last* pada *list* biasa. Langkahnya adalah:
- `(Q.tail)->next = P;`, yaitu `next` elemen terakhir diarahkan ke elemen baru.
- `Q.tail = P;`, yaitu `Tail` dipindahkan ke elemen baru.

Jika *queue* masih kosong, maka `Head` dan `Tail` keduanya langsung diarahkan ke elemen baru.

#### 2. Enqueue pada Representasi Tabel

Pada representasi tabel, penyisipan dilakukan dengan menggeser indeks `Tail` ke indeks berikutnya, kemudian data disimpan pada indeks tersebut. Operasi ini hanya dapat dilakukan jika *queue* belum penuh. Jika *queue* masih kosong, maka `Head` dan `Tail` keduanya diset pada indeks pertama sebelum data disimpan.

### D. Penghapusan Elemen (Dequeue)<br/>

Sub-bagian ini membahas operasi pengambilan elemen dari *queue*. Operasi penghapusan selalu dilakukan pada bagian depan (*head*) dengan syarat *queue* tidak kosong.

#### 1. Dequeue pada Representasi Pointer

`dequeue` mengambil elemen pada bagian depan *queue*. Operasi ini mirip dengan *delete first* pada *list* linear. Langkahnya adalah:
- `P = Q.head;`, yaitu menyimpan alamat elemen depan ke `P`.
- `Q.head = P->next;`, yaitu memindahkan `Head` ke elemen di belakangnya.
- `P->next = Nil;`, yaitu memutuskan elemen yang diambil dari *queue*.
- `return P;`, yaitu mengembalikan alamat elemen yang diambil.

Jika *queue* hanya berisi satu elemen, maka setelah `dequeue` *queue* menjadi kosong.

#### 2. Dequeue pada Representasi Tabel

Pada representasi tabel, data pada indeks `Head` diambil terlebih dahulu, kemudian `Head` digeser sesuai mekanisme alternatif yang digunakan (lihat bagian E). Jika *queue* hanya berisi satu elemen, maka `Head` dan `Tail` dikembalikan ke kondisi kosong.

### E. Queue Representasi Tabel<br/>

Sub-bagian ini membahas pengertian dan tiga alternatif mekanisme *queue* yang menggunakan tabel.

#### 1. Pengertian Representasi Tabel

Pada prinsipnya, representasi menggunakan tabel sama dengan representasi *pointer*. Perbedaan yang mendasar terletak pada manajemen memori serta keterbatasan jumlah antreannya, sebagaimana ditunjukkan pada tabel berikut.

| No | Representasi Tabel | Representasi Pointer |
|----|--------------------|----------------------|
| 1 | Jumlah *queue* terbatas | Jumlah *queue* tak-terbatas |
| 2 | Tidak ada manajemen memori | Ada manajemen memori |

Indeks terbesar yang dapat digunakan pada tabel disebut `Imax`.

#### 2. Deklarasi Struktur Data

Pada ADT *queue* representasi tabel dibuat `struct Queue` yang berisi `info`, yaitu *array* bertipe `infotype`, serta `head` dan `tail` bertipe `int` sebagai penunjuk indeks elemen depan dan belakang. Pada latihan, *array* dibuat berukuran 5 dengan tipe data `integer`. Karena indeks *array* pada C++ dimulai dari 0, kondisi kosong pada implementasi dinyatakan dengan `head = -1` dan `tail = -1`.

#### 3. Alternatif 1 (Head Diam, Tail Bergerak)

Pada alternatif ini, hanya `Tail` yang merupakan indeks elemen terakhir, sedangkan `Head` selalu berada pada indeks pertama jika *queue* tidak kosong. Langkah operasinya adalah:
- Penambahan elemen dilakukan dengan "memajukan" `Tail`. Kasus khusus untuk *queue* kosong karena `Head` harus diset ke indeks pertama.
- Penghapusan elemen dilakukan dengan mengambil elemen `Head`, menggeser semua elemen berikutnya sampai `Tail` satu posisi ke depan, kemudian `Tail` "mundur". Kasus khusus untuk *queue* berelemen satu, yaitu `Head` dan `Tail` dikembalikan ke kondisi kosong.

Algoritma ini mencerminkan pergeseran orang yang sedang mengantre di dunia nyata, tetapi tidak efisien karena setiap penghapusan memerlukan pergeseran elemen.

#### 4. Alternatif 2 (Head Bergerak, Tail Bergerak)

Pada alternatif ini, `Head` dan `Tail` sama-sama berpindah. Langkah operasinya adalah:
- Penambahan elemen sama dengan alternatif 1, yaitu "memajukan" `Tail`.
- Penghapusan elemen dilakukan dengan mengambil elemen `Head`, kemudian `Head` "maju" tanpa menggeser elemen. Kasus khusus untuk *queue* berelemen satu, yaitu `Head` dan `Tail` dikembalikan ke kondisi kosong.

Algoritma ini tidak mencerminkan pergeseran orang mengantre di dunia nyata, tetapi lebih efisien. Namun, suatu saat dapat terjadi kondisi *queue* penuh "semu", yaitu `Tail` sudah mencapai `Imax` padahal masih ada ruang kosong di bagian depan tabel. Pada kondisi ini harus dilakukan pergeseran elemen untuk menciptakan ruang kosong. Pergeseran hanya dilakukan jika dan hanya jika `Tail` sudah mencapai `Imax`.

#### 5. Alternatif 3 (Head dan Tail Berputar)

Pada alternatif ini, `Head` dan `Tail` "berputar" mengelilingi indeks tabel dari awal sampai akhir, kemudian kembali ke awal. Dengan demikian tidak diperlukan lagi pergeseran elemen seperti pada alternatif 2. Langkah operasinya adalah:
- Penambahan elemen dilakukan dengan "memajukan" `Tail`. Jika `Tail` sudah mencapai `Imax`, maka *successor*-nya adalah indeks pertama sehingga `Tail` yang baru adalah indeks pertama.
- Penghapusan elemen dilakukan dengan mengambil elemen `Head`, kemudian `Head` "maju" dengan aturan *successor* yang sama.

Dalam representasi ini, posisi `Head` dapat berada "sebelum" maupun "sesudah" `Tail`. *Queue* dinyatakan penuh jika *successor* dari `Tail` adalah `Head`. Algoritma ini efisien karena tidak perlu pergeseran, dan strategi pemakaian tabel semacam ini sering disebut sebagai *circular buffer*. Salah satu variasinya adalah mengganti representasi `Tail` dengan `Count`, yaitu banyaknya elemen *queue*.

### F. View dan Operasi Tambahan<br/>

Sub-bagian ini membahas operasi lain yang digunakan pada latihan selain *enqueue* dan *dequeue*.

#### 1. View

`printInfo(Q)` atau `viewQueue(Q)` menampilkan seluruh isi *queue* dengan menelusuri elemen mulai dari `Head` sampai `Tail`. Karena itu, elemen yang pertama kali dimasukkan akan tampil paling awal. Pada Alternatif 3, penelusuran dilakukan secara melingkar karena `Head` dapat berada setelah `Tail`.

#### 2. Pengecekan Kondisi Queue

`isEmptyQueue(Q)` mengembalikan nilai *true* jika *queue* kosong, yaitu `head = -1` dan `tail = -1`. `isFullQueue(Q)` mengembalikan nilai *true* jika *queue* penuh. Syarat penuh berbeda pada tiap alternatif:
- Alternatif 1: `tail` sudah berada pada indeks terakhir *array*.
- Alternatif 2: `head` berada pada indeks pertama dan `tail` berada pada indeks terakhir *array*.
- Alternatif 3: *successor* dari `tail` sama dengan `head`.
---

## Guided 1

## queue.h
```C++
#ifndef QUEUE_H
#define QUEUE_H

#include<iostream>
#include<string>
using namespace std;

struct Node
{
    string nama;
    Node *next;
};

struct queue
{
    Node *head, *tail;
};

void CreateQueue (queue &Q);
bool isEmpty(queue Q);
bool isFull(queue Q);
void enQueue (queue &Q, const string &nama);
void deQueue(queue &Q);
void viewQueue(queue Q);
void clearQueue(queue &Q);
#endif
```
## queue.cpp
```C++
#include "queue.h"
void CreateQueue(queue &Q)
{
    Q.head = Q.tail = nullptr;
}

bool isEmpty(queue Q)
{
    return Q.head == nullptr && Q.tail == nullptr;
}

bool isFull(queue Q)
{
    int maxQueue = 20;
    int counter = 0;
    Node *nodeBantu = Q.head;
    while (nodeBantu != Q.tail)
    {
        counter++;
        nodeBantu->next;
    }
    return counter >= maxQueue;
}

void enQueue(queue &Q, const string &nama)
{
    if (isEmpty(Q)){
        Node *nodeBaru = new Node{nama, nullptr};
        Q.head = Q.tail= nodeBaru;
    }else{
        Node *nodeBaru = new Node{nama, nullptr};
        Q.tail->next = nodeBaru;
        Q.tail = nodeBaru;
    }
}

void deQueue (queue &Q){
    if (isEmpty(Q))
    { 
        cout<<"Queue kosong";
    }else{
        Node *nodehapus = Q.head;
        Q.head = Q.head -> next;
        delete nodehapus;
    }
}

void viewQueue (queue Q)
{
    if (isEmpty(Q))
    {
        cout<<"Queue Kosong";
    }else{
        Node *nodeBantu = Q.head;

        while (nodeBantu != nullptr)
        {
            cout<<"Nama: " <<nodeBantu-> nama;
            nodeBantu = nodeBantu ->next;
        }
    }
}

void clearQueue(queue &Q){
    if (isEmpty(Q)){
        cout<<"Queue Kosong";
    }else{
        Node *nodehapus = Q.head;
        while (nodehapus != nullptr){
            nodehapus= nodehapus -> next;
            deQueue(Q);
        }
    }
}
```
## main.cpp
```C++
#include "queue.h"
#include <iostream>
using namespace std;

int main(){
    queue Q;
    CreateQueue (Q);

    enQueue(Q, "aedil ");
    enQueue(Q, "aflah ");
    enQueue(Q, "alif ");
    enQueue(Q, "sukma ");
    enQueue(Q, "alma ");
    enQueue(Q, "iqbal ");
    cout<<endl;

    cout<<"---Isi Queue Setelah enQueue---"<<endl;
    viewQueue(Q);

    deQueue(Q);
    deQueue(Q);
    deQueue(Q);
    deQueue(Q);
    cout<<endl;

    cout<<"--- Isi Queue Setelah Dequeue---"<<endl;
    viewQueue(Q);

    clearQueue(Q);
    return 0; 
}
```

## Penjelasan Kode
Program ini membuat *queue* dengan *linked list* yang dibagi menjadi tiga file, yaitu `queue.h`, `queue.cpp`, dan `main.cpp`. Di `queue.h` ada `struct Node` yang berisi `nama` dan `next`, serta `struct queue` yang berisi `head` (elemen paling depan) dan `tail` (elemen paling belakang). Saat `head` dan `tail` bernilai `nullptr`, artinya *queue* masih kosong. Di `queue.cpp` ada `CreateQueue()` untuk membuat *queue* kosong, `isEmpty()` untuk mengecek kondisi *queue*, `enQueue()` untuk menambah data di belakang (`tail`), dan `deQueue()` untuk menghapus data di depan (`head`). Ada juga `viewQueue()` untuk menampilkan isi *queue* dari `head` sampai `tail`, `clearQueue()` untuk menghapus semua elemen, dan `isFull()` untuk mengecek batas 20 elemen.

Di `main()`, enam nama dimasukkan dengan `enQueue()` secara berurutan, yaitu aedil, aflah, alif, sukma, alma, dan iqbal, sehingga `viewQueue()` menampilkan nama dengan urutan yang sama seperti saat dimasukkan. Setelah `deQueue()` empat kali, empat nama pertama (aedil, aflah, alif, sukma) terhapus dan tampilannya menjadi alma dan iqbal, karena yang pertama masuk adalah yang pertama keluar (FIFO). Terakhir, `clearQueue()` dipanggil untuk menghapus sisa elemen. Fungsi `isFull()` tidak dipanggil di `main()`.

## Guided 2

## queue.h
```C++
#ifndef QUEUE_H
#define QUEUE_H

#include <iostream>
#include <string>
    using namespace std;

const int MAKSIMAL = 5;

struct queue
{
    string nama[MAKSIMAL];
    int head;
    int tail;
};

bool isFull(queue Q);
bool isEmpty(queue Q);
void CreateQueue(queue &Q);
void enQueue(queue &Q, string nama);
void deQueue(queue &Q);
void viewQueue(queue Q);
void clearQueue(queue &Q);

#endif
```
## queue.cpp
```C++
#include "queue.h"
#include <iostream>

using namespace std;

// NOTE :
// Implementasi 1 = head diam, tail bergerak (Queue Linear Statis, kerana head nya tetap diam)
// Implementasi 2 = head bergerak, tail bergerak (Queue Linear Dinamis, karena head & tail nya sama-sama bergerak)
// Implementasi 3 = head dan tail berputar (Queue Circular, karena jika udh mentok tapi masih ada space, diputar sehingga tail bisa ada didepan head)

bool isEmpty(queue Q)
{
    if (Q.head == -1 && Q.tail == -1)
    {
        return true;
    }
    else
    {
        return false;
    }
}

// isFull implmenetasi 1 & 2
bool isFull(queue Q)
{
    if (Q.tail == MAKSIMAL - 1)
    {
        return true;
    }
    else
    {
        return false;
    }
}

//isFull implementasi 3
bool isFull(queue Q){
    if((Q.tail + 1) % MAKSIMAL == Q.head){
        return true;
    } else {
        return false;
    }
}

void CreateQueue(queue &Q)
{ // terbentuk queue dengan head = -1 dan tail = -1
    Q.head = -1;
    Q.tail = -1;
}

// enqueue implementasi 1 & 2
void enQueue(queue &Q, string nama)
{
    if (isFull(Q) == true)
    {
        cout << "Queue sudah penuh!" << endl;
    }
    else
    {
        if (isEmpty(Q) == true)
        {
            Q.head = Q.tail = 0;
        }
        else
        {
            Q.tail++;
        }
        Q.nama[Q.tail] = nama;
        cout << "nama " << nama << " berhasil ditambahkan kedalam queue!" << endl;
    }
}

//enQueue implementasi 3
void enQueue(queue &Q, string nama){
    if(isFull(Q) == true){
        cout << "Queue sudah penuh!" << endl;
    } else {
        if(isEmpty(Q) == true){
            Q.head = Q.tail = 0;
        } else {
            Q.tail = (Q.tail + 1) % MAKSIMAL; // bergerak melingkar
        }
        Q.nama[Q.tail] = nama;
        cout << "nama " << nama << " berhasil ditambahkan kedalam queue!" << endl;
    }
}

// dequeue implementasi 1
void deQueue(queue &Q)
{
    if (isEmpty(Q) == true)
    {
        cout << "Queue kosong!" << endl;
    }
    else
    {
        cout << "Mengahapus data " << Q.nama[Q.head] << "..." << endl;
        for (int i = 0; i < Q.tail; i++)
        {
            Q.nama[i] = Q.nama[i + 1];
        }
        Q.tail--;
        if (Q.tail < 0)
        { // kalo semua isi queue nya udh dikeluarin, set head & tail ke -1
            Q.head = -1;
            Q.tail = -1;
        }
    }
}

// //dequeue implementasi 2
void deQueue(queue &Q){
    if(isEmpty(Q) == true){
        cout << "Queue kosong!" << endl;
    } else {
        cout << "Mengahapus data " << Q.nama[Q.head] << "..." << endl;
        Q.head++;
        if(Q.head > Q.tail){ //kalo elemennya udh abis (head akan lebih 1 dari tail), maka reset ulang head & tail ke -1
            Q.head = -1;
            Q.tail = -1;
        }
    }
}

// //deQueue implementasi 3
void deQueue(queue &Q){
    if(isEmpty(Q) == true){
        cout << "Queue kosong!" << endl;
    } else {
        cout << "Mengahapus data " << Q.nama[Q.head] << "..." << endl;
        if(Q.head == Q.tail){ //kalo elemennya tinggal 1, langsungkan saja head & tail nya reset ke -1
            Q.head = -1;
            Q.tail = -1;
        } else {
            Q.head = (Q.head + 1) % MAKSIMAL; // bergerak melingkar
        }
    }
}

// viewQueue implementasi 1 & 2
void viewQueue(queue Q)
{
    if (isEmpty(Q) == true)
    {
        cout << "Queue kosong!" << endl;
    }
    else
    {
        for (int i = Q.head; i <= Q.tail; i++)
        {
            cout << i - Q.head + 1 << ". " << Q.nama[i] << endl;
        }
    }
    cout << endl;
}

// //viewQueue implementasi 3
void viewQueue(queue Q){
    if(isEmpty(Q) == true){
        cout << "Queue kosong!" << endl;
    } else {
        int i = Q.head;
        int count = 1;
        while(true){
            cout << count << ". " << Q.nama[i] << endl;
            if(i == Q.tail){
                break;
            }
            i = (i + 1) % MAKSIMAL;
            count++;
        }
    }
}
```
## main.cpp
```C++
#include "queue.h"
#include <iostream>

using namespace std;

int main()
{
    queue Q;

    CreateQueue(Q);
    enQueue(Q, "Dimas");
    enQueue(Q, "jovan");
    enQueue(Q, "keith");
    enQueue(Q, "obok");
    enQueue(Q, "pating");
    enQueue(Q, "ambon");
    cout << endl;

    cout << "--- Isi Queue Setelah enQueue ---" << endl;
    viewQueue(Q);
    cout << endl;

    deQueue(Q);
    deQueue(Q);
    deQueue(Q);
    deQueue(Q);
    // deQueue(Q);
    // deQueue(Q);
    cout << endl;

    cout << "--- Isi Queue Setelah deQueue ---" << endl;
    viewQueue(Q);

    return 0;
}
```
## Penjelasan Kode
Program ini membuat *queue* dengan *array* yang dibagi menjadi tiga file, yaitu `queue.h`, `queue.cpp`, dan `main.cpp`. Di `queue.h` ada `struct queue` yang berisi `nama` (*array* berukuran `MAKSIMAL = 5`), `head` sebagai penunjuk elemen paling depan, dan `tail` sebagai penunjuk elemen paling belakang. Saat `head = -1` dan `tail = -1`, artinya *queue* masih kosong. Di `queue.cpp` ada `CreateQueue()` untuk membuat *queue* kosong, `isEmpty()` dan `isFull()` untuk mengecek kondisi *queue*, `enQueue()` untuk menambah data di belakang (`tail`), `deQueue()` untuk menghapus data di depan (`head`), dan `viewQueue()` untuk menampilkan isi *queue* dari `head` sampai `tail`.

File `queue.cpp` berisi tiga implementasi. Implementasi 1 (*head* diam, *tail* bergerak) menggeser semua elemen ke kiri setiap `deQueue()`, sehingga `head` selalu 0. Implementasi 2 (*head* dan *tail* bergerak) cukup menaikkan `head` tanpa menggeser elemen. Implementasi 3 (*circular*) memakai `% MAKSIMAL` sehingga `head` dan `tail` kembali ke indeks 0 setelah melewati indeks terakhir, dan *queue* penuh jika `(tail + 1) % MAKSIMAL == head`.

Di `main()`, enam nama dimasukkan dengan `enQueue()`. Karena kapasitasnya hanya 5, nama terakhir ("ambon") ditolak dengan pesan "Queue sudah penuh!", sehingga `viewQueue()` menampilkan lima nama: Dimas, jovan, keith, obok, pating. Setelah `deQueue()` empat kali, empat nama pertama terhapus dan yang tersisa hanya pating, karena yang pertama masuk adalah yang pertama keluar (FIFO). Hasil ini sama untuk ketiga implementasi.

## Unguided 1

### 1. Buatlah ADT Queue menggunakan ARRAY sebagai berikut di dalam file “queue.h”:

## queue.h
```C++
#ifndef QUEUE_H
#define QUEUE_H

#include <iostream>
using namespace std;

const int MAX = 5;

typedef int infotype;

struct Queue {
    infotype info[MAX];
    int head, tail;
};

void createQueue(Queue &Q);
bool isEmptyQueue(Queue Q);
bool isFullQueue(Queue Q);
void enqueue(Queue &Q, infotype x);
infotype dequeue(Queue &Q);
void printInfo(Queue Q);

#endif
```
## queue.cpp
```C++
#include "queue.h"

void createQueue(Queue &Q) {
    Q.head = -1;
    Q.tail = -1;
}

bool isEmptyQueue(Queue Q) {
    return Q.head == -1 && Q.tail == -1;
}

bool isFullQueue(Queue Q) {
    return Q.tail == MAX - 1;
}

void enqueue(Queue &Q, infotype x) {
    if (isFullQueue(Q)) {
        cout << "Queue penuh" << endl;
    } else {
        if (isEmptyQueue(Q)) {
            Q.head = 0;
            Q.tail = 0;
        } else {
            Q.tail++;
        }
        Q.info[Q.tail] = x;
    }
}

infotype dequeue(Queue &Q) {
    if (isEmptyQueue(Q)) {
        cout << "Queue kosong" << endl;
        return -1;
    }
    infotype x = Q.info[Q.head];
    for (int i = Q.head; i < Q.tail; i++) {
        Q.info[i] = Q.info[i + 1];
    }
    Q.tail--;
    if (Q.tail < 0) {
        Q.head = -1;
        Q.tail = -1;
    }
    return x;
}

void printInfo(Queue Q) {
    cout << " " << Q.head << " - " << Q.tail << " \t | ";
    if (isEmptyQueue(Q)) {
        cout << "empty queue";
    } else {
        for (int i = Q.head; i <= Q.tail; i++) {
            cout << Q.info[i] << " ";
        }
    }
    cout << endl;
}
```
## main.cpp
```C++
#include "queue.h"

int main() {
    cout << "Hello World" << endl;
    Queue Q;
    createQueue(Q);
    cout << "----------------------" << endl;
    cout << " H - T \t | info" << endl;
    cout << "----------------------" << endl;
    printInfo(Q);
    enqueue(Q, 5); printInfo(Q);
    enqueue(Q, 2); printInfo(Q);
    enqueue(Q, 7); printInfo(Q);
    dequeue(Q);    printInfo(Q);
    enqueue(Q, 4); printInfo(Q);
    dequeue(Q);    printInfo(Q);
    dequeue(Q);    printInfo(Q);
    return 0;
}
```

##### Output 1

![Screenshot Output unguided 1_1](https://github.com/hass4ndonnydarmawan/109082500030_Hassan-Donny-Darmawan_SDT/blob/main/modul8/output/1.png)

## Penjelasan Kode
Program ini membuat *queue* dengan *array* menggunakan mekanisme Alternatif 1, yaitu *head* diam dan *tail* bergerak. Di `queue.h` ada `struct queue` yang berisi `nama` (*array* berukuran `MAKSIMAL = 5`), `head`, dan `tail`. Saat `head = -1` dan `tail = -1`, artinya *queue* masih kosong. Pada mekanisme ini, `head` selalu berada di indeks 0 selama *queue* tidak kosong.

Di `queue.cpp`, `enQueue()` menambah data di belakang. Jika *queue* kosong, `head` dan `tail` diset ke 0, jika tidak maka `tail` dinaikkan, lalu data disimpan di indeks `tail`. *Queue* dianggap penuh jika `tail == MAKSIMAL - 1`, dan data baru ditolak dengan pesan "Queue sudah penuh!". `deQueue()` menghapus data di depan dengan menggeser semua elemen satu posisi ke kiri, lalu `tail` dikurangi 1. Jika `tail` menjadi kurang dari 0, artinya elemen sudah habis dan `head` serta `tail` dikembalikan ke -1. `viewQueue()` menampilkan isi *queue* dari `head` sampai `tail`.

Di `main()`, enam nama dimasukkan dengan `enQueue()`. Karena kapasitasnya hanya 5, nama terakhir ("ambon") ditolak, sehingga `viewQueue()` menampilkan Dimas, jovan, keith, obok, pating. Setelah `deQueue()` empat kali, empat nama pertama terhapus satu per satu dan sisanya bergeser ke depan, sehingga yang tersisa hanya pating di indeks 0 (`head = 0`, `tail = 0`). Hasil ini sesuai prinsip FIFO, yaitu yang pertama masuk adalah yang pertama keluar.

## Unguided 2

### 2. Buatlah implementasi ADT Queue pada file “queue.cpp” dengan menerapkan mekanisme queue Alternatif 2 (head bergerak, tail bergerak).

## queue.h
```C++
#ifndef QUEUE_H
#define QUEUE_H

#include <iostream>
using namespace std;

const int MAX = 5;

typedef int infotype;

struct Queue {
    infotype info[MAX];
    int head, tail;
};

void createQueue(Queue &Q);
bool isEmptyQueue(Queue Q);
bool isFullQueue(Queue Q);
void enqueue(Queue &Q, infotype x);
infotype dequeue(Queue &Q);
void printInfo(Queue Q);

#endif
```
## queue.cpp
```C++
#include "queue.h"

void createQueue(Queue &Q) {
    Q.head = -1;
    Q.tail = -1;
}

bool isEmptyQueue(Queue Q) {
    return Q.head == -1 && Q.tail == -1;
}

bool isFullQueue(Queue Q) {
    return Q.head == 0 && Q.tail == MAX - 1;
}

void enqueue(Queue &Q, infotype x) {
    if (isFullQueue(Q)) {
        cout << "Queue penuh" << endl;
        return;
    }
    if (isEmptyQueue(Q)) {
        Q.head = 0;
        Q.tail = 0;
    } else {
        if (Q.tail == MAX - 1) {
            int n = Q.tail - Q.head + 1;
            for (int i = 0; i < n; i++) {
                Q.info[i] = Q.info[Q.head + i];
            }
            Q.head = 0;
            Q.tail = n - 1;
        }
        Q.tail++;
    }
    Q.info[Q.tail] = x;
}

infotype dequeue(Queue &Q) {
    if (isEmptyQueue(Q)) {
        cout << "Queue kosong" << endl;
        return -1;
    }
    infotype x = Q.info[Q.head];
    if (Q.head == Q.tail) {
        Q.head = -1;
        Q.tail = -1;
    } else {
        Q.head++;
    }
    return x;
}

void printInfo(Queue Q) {
    cout << " " << Q.head << " - " << Q.tail << " \t | ";
    if (isEmptyQueue(Q)) {
        cout << "empty queue";
    } else {
        for (int i = Q.head; i <= Q.tail; i++) {
            cout << Q.info[i] << " ";
        }
    }
    cout << endl;
}
```
## main.cpp
```C++
#include "queue.h"

int main() {
    cout << "Hello World" << endl;
    Queue Q;
    createQueue(Q);
    cout << "----------------------" << endl;
    cout << " H - T \t | info" << endl;
    cout << "----------------------" << endl;
    printInfo(Q);
    enqueue(Q, 5); printInfo(Q);
    enqueue(Q, 2); printInfo(Q);
    enqueue(Q, 7); printInfo(Q);
    dequeue(Q);    printInfo(Q);
    enqueue(Q, 4); printInfo(Q);
    dequeue(Q);    printInfo(Q);
    dequeue(Q);    printInfo(Q);
    return 0;
}
```

##### Output 1

![Screenshot Output unguided 1_1](https://github.com/hass4ndonnydarmawan/109082500030_Hassan-Donny-Darmawan_SDT/blob/main/modul8/output/2.png)

## Penjelasan Kode
Program ini membuat *queue* dengan *array* menggunakan mekanisme Alternatif 2, yaitu *head* bergerak dan *tail* bergerak. Di `queue.h` ada `struct queue` yang berisi `nama` (*array* berukuran `MAKSIMAL = 5`), `head`, dan `tail`. Saat `head = -1` dan `tail = -1`, artinya *queue* masih kosong. Berbeda dengan Alternatif 1, pada mekanisme ini `head` tidak selalu di indeks 0, karena `head` ikut berpindah setiap ada data yang dihapus.

Di `queue.cpp`, `enQueue()` menambah data di belakang. Jika *queue* kosong, `head` dan `tail` diset ke 0, jika tidak maka `tail` dinaikkan, lalu data disimpan di indeks `tail`. *Queue* dianggap penuh jika `tail == MAKSIMAL - 1`, dan data baru ditolak dengan pesan "Queue sudah penuh!". `deQueue()` menghapus data di depan dengan cara menaikkan `head` satu posisi tanpa menggeser elemen lain. Jika `head` melewati `tail`, artinya elemen sudah habis dan `head` serta `tail` dikembalikan ke -1. `viewQueue()` menampilkan isi *queue* dari `head` sampai `tail`.

Di `main()`, enam nama dimasukkan dengan `enQueue()`. Karena kapasitasnya hanya 5, nama terakhir ("ambon") ditolak, sehingga `viewQueue()` menampilkan Dimas, jovan, keith, obok, pating. Setelah `deQueue()` empat kali, `head` maju dari indeks 0 ke indeks 4 sedangkan `tail` tetap di indeks 4, sehingga yang tersisa hanya pating. Hasil tampilannya sama dengan Alternatif 1, tetapi proses di dalamnya lebih efisien karena tidak ada pergeseran elemen. Hasil ini sesuai prinsip FIFO, yaitu yang pertama masuk adalah yang pertama keluar.

## Unguided 3

### 3. Buatlah implementasi ADT Queue pada file “queue.cpp” dengan menerapkan mekanisme queue Alternatif 3 (head dan tail berputar).

## stack.h
```C++
#ifndef QUEUE_H
#define QUEUE_H

#include <iostream>
using namespace std;

const int MAX = 5;

typedef int infotype;

struct Queue {
    infotype info[MAX];
    int head, tail;
};

void createQueue(Queue &Q);
bool isEmptyQueue(Queue Q);
bool isFullQueue(Queue Q);
void enqueue(Queue &Q, infotype x);
infotype dequeue(Queue &Q);
void printInfo(Queue Q);

#endif
```
## stack.cpp
```C++
#include "queue.h"

void createQueue(Queue &Q) {
    Q.head = -1;
    Q.tail = -1;
}

bool isEmptyQueue(Queue Q) {
    return Q.head == -1 && Q.tail == -1;
}

bool isFullQueue(Queue Q) {
    return !isEmptyQueue(Q) && (Q.tail + 1) % MAX == Q.head;
}

void enqueue(Queue &Q, infotype x) {
    if (isFullQueue(Q)) {
        cout << "Queue penuh" << endl;
        return;
    }
    if (isEmptyQueue(Q)) {
        Q.head = 0;
        Q.tail = 0;
    } else {
        Q.tail = (Q.tail + 1) % MAX;
    }
    Q.info[Q.tail] = x;
}

infotype dequeue(Queue &Q) {
    if (isEmptyQueue(Q)) {
        cout << "Queue kosong" << endl;
        return -1;
    }
    infotype x = Q.info[Q.head];
    if (Q.head == Q.tail) {
        Q.head = -1;
        Q.tail = -1;
    } else {
        Q.head = (Q.head + 1) % MAX;
    }
    return x;
}

void printInfo(Queue Q) {
    cout << " " << Q.head << " - " << Q.tail << " \t | ";
    if (isEmptyQueue(Q)) {
        cout << "empty queue";
    } else {
        int i = Q.head;
        while (true) {
            cout << Q.info[i] << " ";
            if (i == Q.tail) break;
            i = (i + 1) % MAX;
        }
    }
    cout << endl;
}
```
## main.cpp
```C++
#include "queue.h"

int main() {
    cout << "Hello World" << endl;
    Queue Q;
    createQueue(Q);
    cout << "----------------------" << endl;
    cout << " H - T \t | info" << endl;
    cout << "----------------------" << endl;
    printInfo(Q);
    enqueue(Q, 5); printInfo(Q);
    enqueue(Q, 2); printInfo(Q);
    enqueue(Q, 7); printInfo(Q);
    dequeue(Q);    printInfo(Q);
    enqueue(Q, 4); printInfo(Q);
    dequeue(Q);    printInfo(Q);
    dequeue(Q);    printInfo(Q);
    return 0;
}
```

##### Output 1

![Screenshot Output unguided 1_1](https://github.com/hass4ndonnydarmawan/109082500030_Hassan-Donny-Darmawan_SDT/blob/main/modul8/output/3.png)


## Penjelasan Kode
Program ini membuat *queue* dengan *array* menggunakan mekanisme Alternatif 3, yaitu *head* dan *tail* berputar (*circular queue*). Di `queue.h` ada `struct queue` yang berisi `nama` (*array* berukuran `MAKSIMAL = 5`), `head`, dan `tail`. Saat `head = -1` dan `tail = -1`, artinya *queue* masih kosong. Pada mekanisme ini tidak ada pergeseran elemen, karena `head` dan `tail` bisa kembali ke indeks 0 setelah melewati indeks terakhir.

Di `queue.cpp`, `enQueue()` menambah data di belakang. Jika *queue* kosong, `head` dan `tail` diset ke 0, jika tidak maka `tail` dinaikkan dengan `(tail + 1) % MAKSIMAL` sehingga kembali ke indeks 0 jika sudah mencapai ujung *array*. *Queue* dianggap penuh jika `(tail + 1) % MAKSIMAL == head`, dan data baru ditolak dengan pesan "Queue sudah penuh!". `deQueue()` menghapus data di depan dengan menaikkan `head` memakai aturan yang sama, yaitu `(head + 1) % MAKSIMAL`. Jika `head == tail` (elemen tinggal satu), maka `head` dan `tail` dikembalikan ke -1. `viewQueue()` menampilkan isi *queue* dari `head` sampai `tail` secara melingkar, karena `head` bisa berada setelah `tail`.

Di `main()`, enam nama dimasukkan dengan `enQueue()`. Karena kapasitasnya hanya 5, nama terakhir ("ambon") ditolak, sehingga `viewQueue()` menampilkan Dimas, jovan, keith, obok, pating. Setelah `deQueue()` empat kali, `head` maju ke indeks 4 dan yang tersisa hanya pating. Hasil tampilannya sama dengan Alternatif 1 dan 2, karena `main()` ini belum sampai membuat `tail` berputar ke indeks 0. Perputaran baru terlihat jika setelah beberapa `deQueue()` ada `enQueue()` lagi, sebab data baru akan menempati indeks 0 yang sudah kosong.

````

````
## Kesimpulan

Berdasarkan praktikum yang telah dilakukan, dapat disimpulkan bahwa *queue* adalah struktur data yang bekerja dengan prinsip FIFO (*First In First Out*), yaitu elemen yang pertama masuk adalah elemen yang pertama keluar. Penyisipan (*enqueue*) selalu dilakukan di bagian belakang (`tail`), sedangkan penghapusan (*dequeue*) selalu dilakukan di bagian depan (`head`). Hal ini terbukti pada program, di mana nama yang dimasukkan lebih awal juga yang dihapus lebih awal.

*Queue* dengan representasi tabel (*array*) memiliki kapasitas terbatas, sehingga data yang ditambahkan saat *queue* sudah penuh akan ditolak. Pada praktikum ini terlihat saat nama keenam ditambahkan ke *queue* berkapasitas 5. Kondisi kosong ditandai dengan `head = -1` dan `tail = -1`.

Ada tiga mekanisme *queue* pada representasi tabel yang memberikan hasil akhir yang sama, tetapi berbeda cara kerjanya:

| Alternatif | Mekanisme | Kelebihan | Kekurangan |
|------------|-----------|-----------|------------|
| 1 | `head` diam, `tail` bergerak | Sederhana dan mirip antrean di dunia nyata | Tidak efisien karena setiap `dequeue` menggeser semua elemen |
| 2 | `head` dan `tail` bergerak | Lebih efisien karena `dequeue` tidak menggeser elemen | Bisa terjadi kondisi penuh "semu" sehingga perlu penggeseran |
| 3 | `head` dan `tail` berputar (*circular*) | Paling efisien, tidak perlu pergeseran sama sekali dan ruang kosong dapat dipakai kembali | Logika indeks lebih rumit karena memakai operasi `% MAKSIMAL` |

Dari ketiganya, Alternatif 3 adalah mekanisme yang paling efisien dalam memanfaatkan ruang *array*, sedangkan Alternatif 1 paling mudah dipahami. Pemilihan mekanisme bergantung pada kebutuhan, yaitu antara kesederhanaan kode atau efisiensi penggunaan memori dan waktu proses.

## Referensi

[1] Modul Praktikum Struktur Data — Modul 8: Queue, Fakultas Informatika, Telkom University.
<br>[2] Stroustrup, B. (2013). *The C++ Programming Language* (4th ed.). Addison-Wesley.
<br>[3] Cormen, T. H., Leiserson, C. E., Rivest, R. L., & Stein, C. (2009). *Introduction to Algorithms* (3rd ed.). MIT Press.
<br>[4] cplusplus.com. *Data Structures (struct)*. https://cplusplus.com/doc/tutorial/structures/
<br>[5] cplusplus.com. *Arrays*. https://cplusplus.com/doc/tutorial/arrays/
<br>[6] cplusplus.com. *Pointers*. https://cplusplus.com/doc/tutorial/pointers/
<br>[7] cplusplus.com. *Functions*. https://cplusplus.com/doc/tutorial/functions/