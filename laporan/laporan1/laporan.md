# Laporan Modul 1: Perkenalan Laravel
**Mata Kuliah:** Workshop Web Lanjut   
**Nama:** [Nasywa Ariqa Ridha]  
**NIM:** [2024573010083]  
**Kelas:** [TI-2B]  

---

## Abstrak 
Laporan ini membahas mengenai pengenalan framework Laravel, salah satu framework PHP yang populer untuk pengembangan aplikasi web. Tujuan laporan ini adalah memahami dasar penggunaan Laravel, komponen-komponen utama yang ada di dalamnya, serta konsep arsitektur MVC (Model-View-Controller) yang menjadi pondasi utama Laravel. Dengan memahami dasar ini, mahasiswa dapat membangun aplikasi web yang lebih terstruktur, efisien, dan mudah dikelola.

---

## 1. Pendahuluan
Agar mudah dalam mengembangkan sebuah proyek, web developer menggunakan framework untuk membantu mereka dalam mengembangkan aplikasi web tanpa harus memulai proses dari nol. framework merupakan kumpulan pustaka(library) dan alat(tools). framework menyediakan fitur-fitur umum seperti Routing, Manajemen Basis Data, Autentikasi yang membantu pengembangan aplikasi dengan lebih cepat.

Ada banyak jenis Framework untuk pengembangan web, salah satunya Laravel. Laravel adalah framework b erbasis bahasa pemrograman PHP. dengan Laravel, website yang dihasilkan akan lebih dinamis.

Dalam mengembangkan arsitektur aplikasi terdapat tiga komponen utama yaitu Model, View, dan Controller (MVC). Tujuannya untuk memisahkan logika bisnis, tampilan dan alur kontrol aplikasi yang membuat proses pengembangan terstruktur dan mudah di kelola. Laravel mengikuti arsitektur MVC. Framework lain seperti react misalnya, punya kebebasan menentukan arsitektur dan aturan sendiri atau yang di kenal dengan unopinionated framework. 

Tidak seperti laravel, Laravel sendiri dikenal dengan opinionated framework dimana seluruh fiturnya sudah terstruktur dan siap pakai. Oleh karena itu Laravel tampak lebih rapi dan mudah untuk melakukkan kolaborasi dalam pengembangan. selain itu Laravel cocok jika ingin membuat web aplikasi yang lebih besar karena mendukung proyek berskala besar.

jenis-jenis aplikasi yang cocok menggunakan Laravel dalam pengembangannya di anatar lain :
- platform E-Commerce
- Manajemen dan Sistem ERP
- sistem CRM
- Situs Forum

---

## 2. Komponen Utama Laravel (ringkas)
Tuliskan penjelasan singkat (1–3 kalimat) untuk tiap komponen berikut:
- Blade adalah mesin tamplate yang fungsinya untuk memudahkan dalam pembuatan tampilan web yang menarik dan dinamis. Karena khusus tampilan, struktur blade pada laravel terpisah dari logika bisnis dan alur kontrol. cara kerjanya adalah saat pengguna mengakses halaman web, server mengkonversikan sintaks blade menjadi php murni sebelum menampilkan kembali ke pengguna
- Eloquent adalah fitur yang untuk mengolah data agar aman dan efisien. Dengan eloquent, setiap tabel pada database di representasikan sebagai sebuah model. eloquent digunakan agar struktur tabel jelas dan memiliki relasi antar tabel. eloquent juga menawarkan kode bersih, ringkas, dan mudah dipelihara.
- Routing adalah proses pengiriman permintaan dari pengguna ke bagian yang tepat dalam aplikasi untuk diproses. ketika URL di akses, route menentukan logika yang akan dieksekusi untuk diarahkan ke sebuah closure atau controller tertentu.
- Controllers adalah sebuah class yang berisi fungsi untuk memproses permintaan. controller biasanya digunakan untuk mengambil data dari database, melakukan validasi , dan menyiapkan data yang akan ditampilkan ke view.
- Migrations & Seeders merupakan mekanisme yang memudahkan pengelolaan struktur database dalam pengembangan aplikasi. Migration digunakan untuk membuat tabel, kolom, relasi, sedangkan Seeder digunakan untuk mengisi data awal (dummy data) agar proses pengujian lebih cepat.
- Artisan CLI adalah command line interface bawaan Laravel yang berfungsi menjalankan berbagai perintah otomatis seperti membuat controller, menjalankan migration, seeder, dan testing.
-Testing (PHPUnit) adalah fitur bawaan untuk melakukan pengujian kode. dengan testing, developer dapat memastikan fitur aplikasi berjalan sesuai harapan sebelum dirilis.

---

## 3. Berikan penjelasan untuk setiap folder dan files yang ada didalam struktur sebuah project laravel.
Struktur project Laravel secara umum terdiri dari:
- app/ berisi kode inti aplikasi seperti model, controller, middleware.
- bootstrap/ berisi file bootstrap dan autoloading.
- config/ menyimpan file konfigurasi aplikasi (database, mail, cache).
- database/ berisi migration, seeder, dan factory.
- public/ folder utama yang diakses user, berisi index.php, assets (css, js, gambar).
- resources/ menyimpan blade templates, file bahasa, dan asset mentah (SASS, JS).
- routes/ berisi file route (web.php, api.php).
- storage/ menyimpan log, cache, dan file yang diupload.
- tests/  menyimpan file pengujian aplikasi.
- vendor/ berisi dependency/library dari Composer.

---

## 4. Diagram MVC dan Cara kerjanya
Cara kerja MVC pada Laravel:
- User mengakses URL dan permintaan dikirim ke Route.
- Route memanggil Controller yang sesuai.
- Controller mengolah data (mengambil dari Model jika perlu).
- Data diproses lalu dikirim ke View (Blade template).

![Diagram MVC](/laporan/laporan1/gambar/MVC.png)

---

## 6. Kelebihan & Kekurangan (refleksi singkat)
- kelebihan dari laravel adalah sudah menyediakan banyak fitur bawaan (routing, autentikasi, ORM, migration) sehingga mempercepat pengembangan, dokumentasi jelas, dan komunitas besar.
- Tantangan bagi pemula biasayanya kesulitan memahami struktur folder yang cukup kompleks, penggunaan artisan CLI yang banyak command, serta konsep MVC yang butuh pembiasaan.

---

## 7. Referensi
pengenalan framework-https://www.hostinger.com/id/tutorial/framework-adalah#Apa_Itu_Framework

jenis aplikasi laravel-https://www.feaseo.com/id/types-of-web-application-that-can-be-built-with-laravel.html

konsep MVC laravel-https://kodeologi.id/membuat-aplikasi-blog-sederhana-menggunakan-laravel-12/mengenal-konsep-mvc/

blade laravel-https://rumahcoding.co.id/pengenalan-laravel-blade-membuat-tampilan-yang-dinamis-dan-menarik/

routting dan controller-https://itbox.id/blog/belajar-laravel-route

migration-https://buildwithangga.com/tips/konsep-migration-pada-laravel

Struktur folder Laravel: https://sekolahkoding.com/kelas/laravel-pemula/struktur-folder-laravel

Artisan CLI: https://santrikoding.com/laravel/artisan-cli-laravel

Testing Laravel: https://laravel.com/docs/12.x/testing

---
