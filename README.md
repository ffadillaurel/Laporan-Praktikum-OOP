🐍 Praktikum Python — OOP & Sistem Inventaris
Repositori ini berisi dua file hasil praktikum Python yang membahas konsep Object-Oriented Programming (OOP) secara bertahap, mulai dari konsep dasar hingga implementasi sistem nyata.

📁 Struktur File
praktikum_python/
├── game_rpg.py       # Analisis konsep OOP melalui simulasi game RPG
├── techmaster.py     # Implementasi sistem inventaris elektronik
└── README.md

🎮 game_rpg.py — Analisis OOP dengan Simulasi Game RPG
File ini berisi 6 analisis yang mendemonstrasikan berbagai konsep OOP menggunakan tema karakter game RPG (Mobile Legends).
Konsep yang Dipelajari
AnalisisKonsepPenjelasanAnalisis 1Atribut PublikAtribut objek dapat diakses dan diubah langsung dari luar classAnalisis 2Method & Interaksi ObjekMethod serang() memungkinkan dua objek berinteraksi satu sama lainAnalisis 3Inheritance & super()Menunjukkan apa yang terjadi jika super().__init__() tidak dipanggil — atribut parent tidak tersediaAnalisis 4Enkapsulasi (Name Mangling)Atribut private (__hp) tetap bisa diakses paksa via _NamaClass__atributAnalisis 5Abstract ClassClass abstrak tidak bisa diinstansiasi jika method abstraknya belum diimplementasikanAnalisis 6PolymorphismSetiap subclass mengoverride method serang() dengan perilaku yang berbeda-beda
Output Program
== ANALISIS 1 ==
500
== ANALISIS 2 ==
Layla menyerang Zilong
HP Zilong: 105
== ANALISIS 3 ==
ERROR: 'MageA3' object has no attribute 'name'
== ANALISIS 4 ==
Akses paksa HP: 100
== ANALISIS 5 ==
ERROR: Can't instantiate abstract class HeroA5 without an implementation for abstract method 'serang'
== ANALISIS 6 ==
Eudora (Mage) melempar bola api
Miya (Archer) menembak panah
Estes menyembuhkan teman
Cara Menjalankan
bashpython game_rpg.py

🖥️ techmaster.py — Sistem Inventaris TechMaster
File ini adalah implementasi nyata sistem inventaris barang elektronik menggunakan konsep OOP yang lebih kompleks.
Konsep yang Digunakan

Abstract Base Class (ABC) — BarangElektronik sebagai blueprint class turunan
Enkapsulasi — Atribut __stok dan __harga bersifat private, diakses via @property
Inheritance — Laptop dan Smartphone mewarisi BarangElektronik
Method Override — Setiap subclass mengimplementasikan tampilkan_detail() dan hitung_total() secara berbeda
Validasi Input — Penambahan stok negatif ditolak secara otomatis

Struktur Class
BarangElektronik (ABC)
├── Laptop
│   ├── tampilkan_detail() → "[LAPTOP] nama | Proc: processor"
│   └── hitung_total()     → harga + pajak 10%
└── Smartphone
    ├── tampilkan_detail() → "[SMARTPHONE] nama | Cam: kamera"
    └── hitung_total()     → harga + pajak 5%
Output Program
=== SISTEM INVENTARIS TECHMASTER ===

--- SETUP DATA ---
Berhasil tambah stok ROG Zephyrus: 10 unit
Gagal! Stok tidak boleh negatif (-5)
Berhasil tambah stok iPhone 13: 20 unit

--- TRANSAKSI ---
1. [LAPTOP] ROG Zephyrus | Proc: Ryzen 9
   Beli: 2 unit
   Total: Rp 44.000.000.0

2. [SMARTPHONE] iPhone 13 | Cam: 12MP
   Beli: 1 unit
   Total: Rp 15.750.000.0

TOTAL TAGIHAN: Rp 59.750.000.0
