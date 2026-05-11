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