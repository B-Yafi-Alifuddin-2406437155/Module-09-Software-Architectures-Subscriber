# Module 09 - Software Architectures (Subscribers)

## Tutorial A: Event-Driven Architecture

### a. What is AMQP?
**AMQP (Advanced Message Queuing Protocol)** adalah sebuah protokol standar terbuka di lapisan aplikasi (*application layer*) yang digunakan untuk *message-oriented middleware* (perangkat lunak perantara pengirim pesan). Protokol ini memungkinkan berbagai aplikasi atau sistem (bahkan yang ditulis dengan bahasa pemrograman yang berbeda) untuk saling berkomunikasi dan mengirimkan pesan secara aman, andal, dan asinkron (tidak harus menunggu respons langsung). Fitur utama AMQP meliputi pembuatan antrean pesan (*queuing*), perutean pesan (*routing*), keandalan pengiriman, dan keamanan.

### b. What does it mean? `guest:guest@localhost:5672`, what is the first guest, and what is the second guest, and what is localhost:5672 is for?
String `guest:guest@localhost:5672` adalah format URI (*Uniform Resource Identifier*) koneksi yang digunakan oleh program (seperti *subscriber* atau *publisher*) untuk terhubung ke *message broker* (dalam hal ini RabbitMQ). 
Berikut adalah rincian dari masing-masing komponennya:
- **`guest` (pertama)**: Ini adalah *username* (nama pengguna) bawaan (*default*) untuk login ke dalam RabbitMQ.
- **`guest` (kedua)**: Ini adalah *password* (kata sandi) bawaan (*default*) yang digunakan bersama *username* tersebut.
- **`localhost:5672`**: Ini menunjukkan alamat tujuan (*host*) dan gerbang (*port*) servernya. 
  - `localhost` berarti server RabbitMQ sedang berjalan di komputer lokal (komputermu sendiri). 
  - `5672` adalah nomor *port* standar yang didengarkan oleh RabbitMQ untuk komunikasi jalur AMQP.

### Screenshot Simulation slow subscriber
![Screenshot Simulation slow subscriber](image.png)
Jumlah antrean (queue) bisa menumpuk karena terjadi ketidakseimbangan antara kecepatan Publish (pengiriman pesan oleh Publisher) dan kecepatan Consume (pemrosesan pesan oleh Subscriber), dimana kecepatan Publish lebih tinggi daripada kecepatan Consume

### Multiple Subscribers
![Multiple Subscribers](image-1.png)
Pada gambar di atas, saya menjalankan 3 instance subscriber secara bersamaan. Terlihat bahwa pesan dari publisher dengan NPM 2406437155 tidak menumpuk di satu terminal saja, melainkan terbagi secara merata ke ketiga terminal tersebut. Ini adalah penerapan Horizontal Scaling. Dengan menggunakan RabbitMQ, kita bisa menambah jumlah "pekerja" (subscriber) dengan mudah tanpa mengubah kode publisher. RabbitMQ mendistribusikan pesan menggunakan mekanisme Round Robin, sehingga beban kerja (workload) terbagi rata. Hal ini sangat efektif untuk menangani lonjakan trafik tinggi agar satu instance tidak mengalami crash atau overhead.

### Monitoring Message Rates
![Monitoring Message Rates](image-2.png)
Grafik pada dashboard RabbitMQ menunjukkan adanya lonjakan (spike) yang tajam pada bagian Message rates. Warna kuning menunjukkan pesan yang dipublikasikan (Publish rate) dan warna ungu/merah menunjukkan pesan yang dikirim/diterima oleh subscriber (Delivery rate). Spike ini terjadi karena publisher mengirimkan 5 pesan sekaligus dalam waktu yang sangat singkat. Karena saya menggunakan 3 subscriber, antrean (queue) tersebut langsung diproses dengan cepat, sehingga grafik kembali ke posisi idle (nol) dalam waktu singkat. Pola ini menunjukkan bahwa arsitektur kita sudah responsif; broker pesan (RabbitMQ) berhasil menampung luapan data sementara subscriber menyelesaikannya secara paralel.

## Potential Improvements for Production-Ready System

ada beberapa hal yang bisa ditingkatkan untuk membuat sistem ini lebih siap digunakan

### 1. Robust Error Handling
Saat ini, kode masih banyak menggunakan `.unwrap()` yang dapat menyebabkan aplikasi mengalami *crash* (*panic*) seketika jika terjadi masalah pada koneksi broker atau proses serialisasi.
* **Improvisasi:** Mengganti `.unwrap()` dengan penanganan error yang proper menggunakan *pattern matching* (`match` atau `if let`) atau operator `?`. Selain itu, perlu ditambahkan logika **Retry Mechanism** agar aplikasi dapat mencoba menyambung kembali secara otomatis jika koneksi ke RabbitMQ terputus.

### 2. Configuration Management
URL RabbitMQ, *username*, dan *password* saat ini masih di-*hardcode* di dalam kode sumber (`main.rs`).
* **Improvisasi:** Menggunakan **Environment Variables** (misalnya melalui file `.env`) untuk menyimpan kredensial dan URL broker. Hal ini meningkatkan keamanan (kredensial tidak tersimpan di repositori) dan memudahkan konfigurasi saat berpindah dari lingkungan *development* ke *production*.

### 3. Manual Message Acknowledgement
Dalam konfigurasi saat ini, jika Subscriber mati mendadak tepat setelah mengambil pesan dari antrean tetapi belum selesai memprosesnya, pesan tersebut bisa hilang selamanya.
* **Improvisasi:** Mengimplementasikan **Manual Acknowledgement (Ack)**. Dengan fitur ini, Subscriber hanya akan mengirimkan sinyal konfirmasi ke RabbitMQ setelah fungsi `handle` benar-benar selesai dieksekusi. Jika Subscriber mati di tengah jalan, RabbitMQ akan menganggap pesan belum sukses diproses dan akan mengirimkannya ulang ke Subscriber lain yang tersedia.

### 4. Concurrency dengan Tokio Tasks
Subscriber saat ini memproses pesan secara sekuensial (satu per satu). Jika satu proses memakan waktu lama (seperti simulasi `sleep`), pesan berikutnya akan tertahan di antrean meskipun CPU masih memiliki sumber daya.
* **Improvisasi:** Memanfaatkan kemampuan asinkron dari `tokio` dengan menggunakan `tokio::spawn` untuk setiap pesan yang masuk. Dengan memproses setiap pesan di dalam *task* yang terpisah secara paralel, sistem dapat menangani *throughput* yang jauh lebih tinggi tanpa terhambat oleh satu proses yang lambat.