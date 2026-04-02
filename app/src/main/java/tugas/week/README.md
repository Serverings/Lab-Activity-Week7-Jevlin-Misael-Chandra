1. karena linked list itu tidak bisa langsung start dengen menyebut indexnya seperti array linkedlist perlu head node agar kita tau dari mana titik mulainya sebuah data kalau tidak ada head maka kita tidak tau mana data yang akan menjadi titik mulainya

2. karena pada node di linkedlist itu tidak tersusun langsung bersebelahan di memori next itu berguna sebagai pointer untuk menunjuk setelah membaca data ini dia akan membaca data yang mana lagi node itu tidak langsung saling terhubung tanpa pointer dan saat pointernya null atau kosong dia akan langsung berhenti membaca walaupun masih ada data yang belum dibaca

3. karena instruksi dalam array itu sangat banyak untuk meminndahkan angka ke depan dia harus memindahkan angka lainnya di geser 1 per 1 ke arah kanan untuk bisa menambahkan angka baru di depannya sedangkan di linkedlist bisa langsung memindahkannya dengan mengubah headnya sesuai dengan yang dia mau dan tinggal arahkan saja next angka di headnya itu ke reference selanjutnya maka itu sudah mengubah seluruh urutan yang akan bertambah 1 tidak seperti array yang harus menggeser sebanyak jumlah datanya

4. Urutan pada insertAtBeginning() sangat penting
newNode.next = head;
head = newNode;
harus dilakukan seperti itu agar node baru tetap terhubung dengan list sebelumnya.
Jika dibalik, maka node baru akan menunjuk ke dirinya sendiri dan menyebabkan kesalahan (loop).
Jadi, koneksi ke node lama harus dibuat terlebih dahulu sebelum memindahkan head.

5. Kondisi pada display() harus menggunakan current != null bertujuan agar semua node, termasuk node terakhir, dapat ditampilkan.
Jika menggunakan while (current.next != null), maka node terakhir tidak akan diproses sehingga data yang ditampilkan menjadi tidak lengkap.

6. Array, karena array bisa langsung mengakses data mirip seperti switch case cukup memasukkan index nya saja makan bisa langsung mendapatkan data urutann ke berapa berbeda dengan linked list kalau linked list dia akan berjalan satu satu dan di cek 1 per 1 untuk mencari angkanya misalnya dari angka sini harus ke urutan ke sini terlebih dahulu

7. Struktur yang lebih baik adalah linked list. Karena pada linked list, angka yang di masukkan di awal dapat dilakukan dengan cepat tanpa perlu menggeser elemen lain. Cukup dengan membuat node baru dan mengubah referensi head. Sebaliknya, pada array, penyisipan di awal memerlukan pergeseran semua elemen ke belakang, sehingga kurang efisien.

8. Linked list menggunakan lebih banyak memori karena setiap node tidak hanya menyimpan data, tetapi juga menyimpan referensi (pointer) ke node berikutnya (next). Sedangkan array hanya menyimpan data saja tanpa tambahan referensi. Oleh karena itu, penggunaan memori pada linked list lebih besar dibandingkan array.