# Technical Design Document
## Incremental Game Firebase

| Time | Ver | Author | Changes |
| --- | --- | --- | --- |
| 04-10-2021 | 1.0 | Lii'zza Sulistio | _Initial Document_ |
| 06-10-2021 | 1.1 | Lii'zza Sulistio | Menambahkan _Introduction_ dan _Technical Overview_ |
| 06-10-20201 | 1.2 | Lii'zza Sulistio | Menambahkan _Technical Feature_, _Technical Design_, _Administrative Data_, _Reusable Codes_, dan _Other Notes_ |

# Table of Content
Dapat dilihat pada _sidebar_ yang ada di samping halaman ini.

# 1. Introduction
_Incremental Game_ atau yang memiliki nama lain _clicker game_ merupakan suatu gim kasual yang dapat dimainkan dengan cara melakukan _tap tap_ atau _click_ pada objek yang terdapat di layar pemain. Pemain juga dapat melakukan _unlock_ dan melakukan _upgrade_ pada _resource_ yang disediakan untuk memperbesar jumlah koin yang didapatkan nantinya. Lalu, _game_ ini menggunakan 2 tipe penyimpanan, yaitu penyimpanan lokal atau yang terdapat di perangkat masing-masing pemain, dan penyimpanan _cloud_ yang memanfaatkan implementasi dari Firebase. Pada penyimpanan _cloud_ sendiri, gim ini juga menggunakan fitur _analytics_ yang sudah disediakan oleh Firebase. Perangkat utama yang digunakan untuk memainkan gim ini adalah perangkat dengan sistem operasi Android.

## _1.1 Purpose & Objective_
_Incremental Game_ ditargetkan pada pemain gim kasual, terutama pemain yang menyukai tipe permainan _clicker game_. Hal ini dikarenakan gim yang dibuat bersifat fleksibel yaitu dapat dimainkan secara daring maupun luring, serta mekaniknya yang sederhana juga membuat gim ini dapat dimainkan kapan saja.
Adapun target yang ingin dicapai dari gim ini adalah "mengumpulkan _gold_ atau _coin_ sebanyak-banyaknya" dengan menekan objek koin yang terdapat pada layar serta melakukan _unlock_ dan _upgrade_ dari _resource_ yang ada. Di sisi lain, pemain juga akan mendapatkan 10% sejumlah koin yang di-_tap_ secara pasif.

## _1.2 Project Scope_
Pada gim ini akan mengimplementasikan fitur-fitur di bawah ini:
- Mendapatkan _gold_ atau koin dengan menggunakan _right click mouse_ atau _finger touch_.
- Mendapatkan _gold_ atau koin secara pasif.
- Menampilkan daftar _resource_ yang disediakan dalam gim.
- Melakukan _unlock_ pada _resource_ yang disediakan dengan cara menukarkan koin yang sudah dimiliki.
- Melakukan _upgrade_ pada _resource_ yang disediakan dengan cara menukarkan koin yang sudah dimiliki.
- Menampilkan atau memvisualisasikan jumlah _gold_ atau koin yang didapat dari setiap _tap_-nya.
- Memberikan animasi _gold_ atau koin yang berputar.
- Memuat data pemain yang disimpan dalam penyimpanan lokal.
- Memuat data pemain yang disimpan dalam penyimpanan _cloud_ dengan ID berdasarkan ID perangkat pemain.
- Melakukan _analytics_ pemain pada penyimpanan _cloud_.

# 2. Technical Overview
Pada bab ini akan membahas kebutuhan _technical_ yang digunakan dalam pengembangan gim ini.

## _2.1 Target System Requirements_
- **Platform/OS**: Android 4.1 API level 16
- **RAM**: 512MB

## _2.2 Tools Used_
| User(s) | Tool | Use |
| --- | --- | --- | 
| Programmer | Unity | Version 2018.3.3f1 | 
| Programmer | Java SDK | jdk.1.8.0_241 |
| Programmer | Android SDK | API level 29 |

## _2.3 Engines & Middleware_
Gim ini dibuat menggunakan Unity _game engine_ dengan _workspace_ 2D. Adapun penggunaan UI dan gameObject yang ada berasal dari Unity untuk mempermudah pengerjaan.

## _2.4 File Format_
| Type | Format | Description |
| --- | --- | --- |
| Game Scene | .unity | digunakan untuk menyimpan gameObject |
| Asset(s) | .png | gambar yang digunakan dalam gim |
| Script(s) | .cs | _script_ yang digunakan dalam gim |

## _2.5 Technical Code_
### 2.5.1 Technical Specification
| - | - |
| --- | --- |
| **Platform** | Android/_mobile_ |
| **Programming Language** | C# |

# 3. Technical Feature
Pada bab ini akan membahas fitur-fitur apa saja yang digunakan pada gim ini.

## _3.1 Mendapatkan gold atau koin dengan menggunakan right click mouse atau finger touch_
Pemain dapat mengumpulkan _gold_ dengan cara melakukan _tap tap_ pada layar perangkat, jumlah koin yang didapat berdasarkan _unlocked resource_ maupun _upgraded resource_.

### 3.1.1 Solution 1
Menggunakan gameObject dengan tipe Image sebagai _child_ dari Canvas, kemudian melakukan implementasi dari _interface_ `IPointerDownHandler` agar gim dapat mendeteksi _mouse click_ yang sedang berjalan sampai _mouse_ itu terangkat. Kemudian hasil dari klik yang dilakukan pada area ini akan dijumlah. Setelah itu, _asset_ koin dimasukkan ke dalam area sebagai visualisasi dari _gold_ atau koin yang sedang dikumpulkan.

### 3.1.2 Selected Implementation
Solusi pertama dipilih karena _interface_ `IPointerDownHandler` akan langsung menyesuaikan secara otomatis dengan _canvas_.

## _3.2 Mendapatkan gold atau koin secara pasif_
Pada game ini, pemain juga bisa mendapatkan gold atau koin secara pasif.

### 3.2.1 Solution 1
Variable `AutoCollectPercentage` diset di awal kemudian dibuat berada di antara 0f sampai 1f. Setelah itu, _libray_ `Time.unscaledDeltaTime` digunakan untuk mendapatkan koin tiap detiknya dan menjalankan fungsi `CollectPerSecond`. Kemudian koin yang sudah didapatkan akan ikut dijumlahkan pada total koin milik pemain dan jumlah tersebut akan dibulatkan menjadi angka desimal dengan 1 angka di balakan koma.

### 3.2.2 Selected Implementation
Solusi pertama dipilih karena _library_ `Time` yang sudah disediakan oleh Unity cukup efisien dalam pengaplikasiannya.

## _3.3 Menampilkan daftar resource yang disediakan dalam gim_
Pada gim ini, pemain dapat melihat daftar _resource_ apa saja yang dapat dimanfaatkan dalam menambah _boost_ dari koin yang di-_tap_ oleh pemain.

### 3.3.1 Solution 1
_Resource_ yang akan ditampilkan, dibuat dengan menggunakan gameObject `Button` yang telah disediakan oleh Unity. Kemudian _assign value_ akan dimasukkan melalui _source code_ yang ada, sehingga tampilan dari _button_ nantinya akan menjadi fleksibel. Setelah itu, tambahkan _listener_ agar _button_ tersebut dapat ditekan oleh pemain. Kemudian hasil dari pembuatan gameObject dan script ini akan disimpan pada prefab.

### 3.3.2 Selected Implementation
Solusi pertama dipilih karena implementasinya cenderung mudah dan efisien karena pergantian teks pada _button_ dapat dilakukan secara dinamis.

## _3.4 Melakukan unlock pada resource yang disediakan dengan cara menukarkan koin yang sudah dimiliki_
Pemain dapat melakukan _unlock_ pada _resource_ yang ada untuk mempercepat penambahan koin yang dimiliki pemain.

### 3.4.1 Solution 1
Pada _initial resource_ beberapa _resource_ tidak ditampilkan pada layar sebelum pemain melakukan _unlock_ pada _resource_ tersebut. Kemudian, jika pemain sudah melakukan _unlock_, maka _resource_ yang memiliki harga lebih tinggi akan tampil. Jika koin yang dimiliki oleh pemain kurang, maka pemain tidak dapat melakukan _unlock_, jika jumlah koin lebih dari samadengan harga _resource_ maka pemain dapat melakukan _unlock_ pada _resource_ tersebut.

### 3.4.2 Selected Implementation
Solusi pertama dipilih agar pemain dapat fokus untuk melakukan _unlock_ pada _resource_ yang harganya lebih murah terlebih dahulu.

## _3.5 Melakukan upgrade pada resource yang disediakan dengan cara menukarkan koin yang sudah dimiliki_
Pemain dapat melakukan _upgrade_ pada _resource_ yang sudah di-_unlock_ sebelumnya.

### 3.5.1 Solution 1
Pada prefabs yang sudah ada akan digunakan kembali, hanya saja _value_ dan teks yang ditampilkan di layar akan diubah menyesuaikan harga dari setiap _resource_. Setelah itu pemain dapat melakukan _upgrade_ jika jumlah koin yang dimiliki oleh pemain cukup.

### 3.5.2 Selected Implementation
Solusi pertama dipilih karena hanya cara itu yang dapat diimplementasikan untuk saat ini.

## _3.6 Menampilkan atau memvisualisasikan jumlah gold atau koin yang didapat dari setiap tap-nya_
Ketika melakukan _tap tap_ pada layar, pemain dapat melihat berapa jumlah koin yang dihasilkan setiap 1 kali _tap_.

### 3.6.1 Solution 1
Animasi ini menggunakan UI berjenis `Text` yang sudah disediakan oleh Unity dan disimpan sebagai prefab, kemudian untuk _set value_ dari setiap _tap_ ini akan diatur pada _script_ `GameManager`.

### 3.6.2 Selected Implementation
Solusi pertama dipilih karena teks yang ditampilkan pada layar pemain akan bersifat dinamis, yaitu berubah sesuai _resource_ yang telah di-_unlock_ dan di-_upgrade_ oleh pemain.

## _3.7 Memberikan animasi gold atau koin yang berputar_
Pada layar pemain akan menampilkan _gold_ atau koin pada bagian _tap_ yang sedang berputar.

### 3.7.1 Solution 1
Pada _asset_ koin akan ditambahkan efek animasi berputar dengan memanfaatkan fungsi `LerpUnclamped` dan `Rotate` yang dapat dilihat pada kode berikut ini
`CoinIcon.transform.localScale = Vector3.LerpUnclamped(CoinIcon.transform.localScale, Vector3.one * 2f, 0.15f);
CoinIcon.transform.Rotate(0f, 0f, Time.deltaTime * -100f);`

### 3.7.2 Selected Implementation
Solusi pertama dipilih karena hanya itu yang dapat diimplementasikan untuk saat ini.

## _3.8 Memuat data pemain yang disimpan dalam penyimpanan lokal_
Pemain dapat memilih untuk memuat data yang sudah ada di dalam perangkat milik pemain sebelum memulai permainan.

### 3.8.1 Solution 1
Pada awal mula gim dijalankan pada perangkat pemain, sistem akan membuat PlayerPrefs baru yang akan disimpan dalam format JSON secara otomatis. Jika pemain ingin menggunakan data yang sudah disimpan, maka pemain hanya perlu memilih tombol 'Load from Local' saja.

### 3.8.2 Selected Implementation
Solusi pertama dipilih karena format JSON itu sendiri cukup ringan dan mudah dipahami.

## _3.9 Memuat data pemain yang disimpan dalam penyimpanan cloud dengan ID berdasarkan ID perangkat pemain_
Pemain dapat juga mengunggah progress permainannya ke penyimpanan _cloud_, yang pada gim ini memanfaatkan Firebase.

### 3.9.1 Solution 1
Jika pemain belum pernah menyimpan progress permainannya dalam penyimpanan _cloud_, maka sistem akan otomatis membuat ID baru berdasarkan ID perangkat yang digunakan oleh pemain. Kemudian, jika ternyata pemain sedang dalam keadaan luring, maka gim akan memuat data yang disimpan dalam penyimpanan lokal terlebih dahulu. Format penyimpanan yang digunakan pun sama, yaitu dalam format JSON.

### 3.9.2 Selected Implementation
Solusi pertama dipilih karena implementasi dengan menggunakan Firebase tergolong mudah untuk diterapkan.

## _3.10 Melakukan analytics pemain pada penyimpanan cloud_
Pada bagian ini, hanya pihak _developer_ saja yang dapat mengakses dan melakukan _analytics_ pemain pada penyimpanan _cloud_.

### 3.10.1 Solution 1
Hasil dari setiap pemilihan penyimpanan pada _cloud_ akan secara otomatis disimpan dan memanfaatkan fitur yang disediakan oleh Firebase.

### 3.10.2 Selected Implementation
Solusi pertama dipilih karena kompatibilitasnya dan implementasinya mudah digunakan pada Unity.

# 4. Technical Design
Pada bab ini akan membahas desain-desain yang digunakan pada pengembangan gim ini.

## _4.1 Class Diagram_
![Class Diagram](https://user-images.githubusercontent.com/58472359/136216051-e522d243-e204-40e0-b871-7537b3232185.jpg)

## _4.2 Activity Diagram_
![Activity Diagram](https://user-images.githubusercontent.com/58472359/136216086-fe929266-a954-446a-bf05-93e59fcbecf0.jpg)

# 5. Administrative Data
Dikarenakan gim ini hanya memanfaatkan Firebase dalam pengembangannya, maka detail yang ada pun hanyalah detail Firebase.

## 5.1 Firebase (Database)
| Item(s) | Description |
| --- | --- |
| Email | l*******@gmail.com |
| Password | **************** |
| Project Name | DILo Incremental Game |
| Project ID | dilo---incremental-game-a8744 |
| Project Number | 63059149482 |
| Default GCP Resource Location |  nam5 (us-central) |
| App ID | 1:63059149482:android:cb0b5662bc6da3c06946d3 |
| Package Name | com.dilo.incrementalgame |

# 6. Reusable Codes
Pada saat gim dan dokumen ini dibuat, tidak ada _reusable codes_ yang digunakan dalam pengembangan gim ini.

# 7. Other Notes
Hasil akhir dari gim ini diimplementasikan pada perangkat dengan sistem operasi Android, namun pada proses pembuatan dan pengecekannya menggunakan perangkat dengan sistem operasi macOS Mojave (versi 10.14.6).