# OWASP-Juice-Shop-IDOR-Broken-Object-Level-Authorization

Deskripsi:
Insecure Direct Object Reference (IDOR) atau Broken Object Level Authorization (BOLA) adalah kerentanan kontrol akses yang terjadi ketika aplikasi mengekspos referensi langsung ke objek internal di sisi server tanpa memverifikasi apakah pengguna yang meminta memiliki hak akses atas objek tersebut. Penyerang atau pengguna terautentikasi dapat memanipulasi parameter pengidentifikasi objek pada permintaan HTTP untuk mengakses atau berinteraksi dengan data milik pengguna lain.

OWASP-Juice-Shop-IDOR
Temuan kerentanan Broken Access Control dalam bentuk Insecure Direct Object Reference (IDOR / BOLA) pada endpoint keranjang belanja, catatan rekognisi trafik, penilaian dampak, dan referensi standar keamanan pada OWASP Juice Shop ([http://172.17.0.1:3000](http://172.17.0.1:3000)) menggunakan Firefox dan Burp Suite Professional.

Ringkasan Temuan

* Jenis Kerentanan: Broken Access Control — Insecure Direct Object Reference (IDOR) / Broken Object Level Authorization (BOLA)


* Aplikasi Target: OWASP Juice Shop ([http://172.17.0.1:3000](http://172.17.0.1:3000))


* Endpoint dan Parameter Terdampak: GET /rest/basket/:id (pengujian pada /rest/basket/1 dan /rest/basket/2)


* Akun Penguji: Customer (dengan token Bearer JWT dan cookie token yang sama pada setiap permintaan)


* Perilaku yang Diamati: Permintaan GET menuju /rest/basket/1 dan /rest/basket/2 yang menggunakan kredensial sesi akun penguji mengembalikan status HTTP 200 OK beserta data keranjang milik UserId 1 (Apple Juice, Orange Juice, Eggfruit Juice) dan UserId 2 (Raspberry Juice), baik pada Burp Repeater maupun saat dibuka di peramban Firefox.



Catatan Teknis dan Rekognisi

* Lingkungan Pengujian Manual: Aplikasi OWASP Juice Shop dijalankan secara manual pada lingkungan lokal ([http://172.17.0.1:3000](http://172.17.0.1:3000)) dan diakses melalui Firefox serta Burp Suite Professional v2022.8.2.


* Validasi Kepemilikan Objek: Endpoint GET /rest/basket/{id} memproses parameter ID keranjang secara langsung dan mengembalikan objek keranjang beserta daftar produk dan jumlah item di dalamnya tanpa mencocokkan nilai UserId pada data keranjang dengan identitas pengguna pada token JWT.


* Pengamatan Burp Suite Pro dan Firefox: Trafik dari Firefox diproksikan ke Burp Suite Professional v2022.8.2 pada target [http://172.17.0.1:3000](http://172.17.0.1:3000), ditangkap pada tab Proxy Intercept, dikirim ke Repeater untuk mengubah nilai ID keranjang menjadi 1 dan 2, lalu juga dibuka langsung di peramban Firefox melalui fitur pembukaan respons/permintaan di peramban.


* Header dan Cookie Respons: Respons JSON dengan status 200 OK menyertakan header seperti Content-Type: application/json; charset=utf-8, Access-Control-Allow-Origin: *, serta X-Recruiting: /#/jobs.


* Catatan Keamanan Dokumentasi: Pada bukti log dan tangkapan layar, nilai token JWT serta alamat email akun penguji disamarkan sebelum dipublikasikan ke repositori.

Dampak

* Kebocoran Data Keranjang Pengguna Lain: Pengguna terdaftar dapat melakukan enumerasi ID keranjang secara berurutan untuk melihat isi keranjang belanja, produk yang dipilih, kuantitas item, serta status kupon milik pengguna lain.


* Pemetaan Aktivitas Akun: Informasi mengenai isi keranjang dan riwayat item yang ditambahkan dapat membantu pihak yang tidak berwenang memantau aktivitas belanja pengguna lain di dalam aplikasi.


* Risiko Lanjutan pada Operasi Objek: Apabila mekanisme pengecekan kepemilikan objek yang sama tidak diterapkan pada operasi lain yang berkaitan dengan keranjang, potensi penyalahgunaan dapat meluas ke modifikasi atau pengelolaan sumber daya milik pengguna lain.

Log Bukti

* Screenshot_2026-11-30_08_00_57.png: Tampilan halaman keranjang belanja (Your Basket) pada peramban Firefox untuk akun penguji di [http://172.17.0.1:3000/#/basket](http://172.17.0.1:3000/#/basket).


* Screenshot_2026-11-30_08_01_16.png: Tab Proxy Intercept pada Burp Suite Professional yang menangkap permintaan GET /rest/basket/1 HTTP/1.1 menuju 172.17.0.1:3000.


* Screenshot_2026-11-30_08_01_26.png: Tab Repeater pada Burp Suite Professional untuk GET /rest/basket/1 yang mengembalikan respons HTTP/1.1 200 OK berisi data keranjang milik UserId 1.


* Screenshot_2026-11-30_08_02_47.png: Dialog pembukaan respons di peramban dari Burp Suite Repeater untuk permintaan GET /rest/basket/1.


* Screenshot_2026-11-30_08_02_58.png: Tampilan respons JSON mentah untuk [http://172.17.0.1:3000/rest/basket/1](https://www.google.com/search?q=http://172.17.0.1:3000/rest/basket/1) di peramban Firefox yang menampilkan data keranjang milik UserId 1.


* Screenshot_2026-11-30_08_07_23.png: Tab Repeater pada Burp Suite Professional setelah mengubah parameter menjadi GET /rest/basket/2 yang mengembalikan respons HTTP/1.1 200 OK berisi data keranjang milik UserId 2.


* Screenshot_2026-11-30_08_07_50.png: Dialog pengulangan permintaan di peramban dari Burp Suite Repeater untuk GET /rest/basket/2.


* Screenshot_2026-11-30_08_08_04.png: Tampilan respons JSON mentah untuk [http://172.17.0.1:3000/rest/basket/2](https://www.google.com/search?q=http://172.17.0.1:3000/rest/basket/2) di peramban Firefox yang menampilkan data keranjang milik UserId 2.



Referensi

* Status CVE: Tidak Berlaku (Tidak ada ID CVE yang ditetapkan karena OWASP Juice Shop adalah aplikasi latihan yang sengaja dibuat rentan, sehingga temuan dipetakan ke klasifikasi kerentanan standar dibandingkan CVE perangkat lunak tertentu)
* OWASP Top 10:2021 - A01:2021 Broken Access Control ([https://owasp.org/Top10/A01_2021-Broken_Access_Control/](https://owasp.org/Top10/A01_2021-Broken_Access_Control/))
* OWASP API Security Top 10:2023 - API1:2023 Broken Object Level Authorization
* CWE-639: Authorization Bypass Through User-Controlled Key
* Dokumentasi OWASP Juice Shop: [https://pwning.owasp-juice.shop/](https://pwning.owasp-juice.shop/)
