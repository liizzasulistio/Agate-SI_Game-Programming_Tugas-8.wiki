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
- Melakukan _unlock_ pada _resource_ yang disediakan dengan cara menukarnya dengan koin yang sudah dimiliki.
- Melakukan _upgrade_ pada _resource_ yang disediakan dengan cara menukarnya dengan koin yang sudah dimiliki.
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

## _3.1 Mendapatkan _gold_ atau koin dengan menggunakan _right click mouse_ atau _finger touch_ _
Pemain dapat mengumpulkan _gold_ dengan cara melakukan _tap tap_ pada layar perangkat, jumlah koin yang didapat berdasarkan _unlocked resource_ maupun _upgraded resource_

### 3.1.1 
### 3.1.2
### 3.1.3


## 3.2
## 3.3
## 3.4
## 3.5

# 4. Technical Design
Pada bab ini akan membahas desain-desain yang digunakan pada pengembangan gim ini.

## _4.1 Class Diagram_
![Class Diagram](https://imgur.com/a/5ofrIfl)
<blockquote class="imgur-embed-pub" lang="en" data-id="a/5ofrIfl" data-context="false" ><a href="//imgur.com/a/5ofrIfl"></a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>

## _4.2 Activity Diagram_
![Activity Diagram](https://imgur.com/a/2kaw4sd)

# 5. Administrative Data
# 6. Reusable Codes
# 7. Other Notes