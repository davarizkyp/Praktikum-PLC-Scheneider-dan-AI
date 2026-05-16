# PLC Schneider + AI MediaPipe Modbus TCP

## Ringkasan
Program ini menghubungkan PLC Schneider dengan laptop AI melalui protokol Modbus TCP. AI menggunakan MediaPipe untuk mendeteksi gerakan jari dari webcam, lalu menyalakan output PLC berdasarkan status jari tersebut. Selain itu, GUI di laptop juga menampilkan status output PLC dan bisa digunakan untuk kontrol manual.

## Topologi Jaringan
- PLC Schneider: `192.168.1.50`
- Laptop / AI: `192.168.1.2`
- Port Modbus: `502`

Laptop berfungsi sebagai Modbus TCP client, sedangkan PLC berfungsi sebagai Modbus TCP server. Semua komunikasi Modbus berlangsung di jaringan lokal yang sama.

## Komponen Utama
- `ROS_PLC_AI/modbus_gui.py`: aplikasi utama GUI Python yang menggabungkan MediaPipe, OpenCV, PyQt5, dan pymodbus.
- `ROS_PLC_AI/src/mediapipe_modbus`: kode tambahan ROS untuk komunikasi dan kamera.
- `ROS_PLC_AI/requirements.txt`: daftar dependensi Python.

## Cara Kerja Program AI + GUI
1. Webcam membaca video secara real-time.
2. MediaPipe mendeteksi tangan dan status jari.
3. Setiap jari yang diangkat diterjemahkan menjadi nilai logika.
4. Aplikasi Python mengirim perintah `write_coil` ke PLC pada alamat `200`, `201`, `202`, `203` untuk menyalakan output.
5. Aplikasi Python juga membaca status coil PLC pada alamat `100`, `101`, `102`, `103` dan menampilkannya di GUI.

## Alamat Modbus yang Digunakan
- Read coil: `100` sampai `103`
  - Digunakan oleh laptop untuk membaca status PLC.
- Write coil: `200` sampai `203`
  - Digunakan oleh laptop untuk mengirim perintah kontrol ke PLC.

## Penjelasan Program PLC Schneider
Program PLC menggunakan internal memory dan modul komunikasi untuk menyambungkan data Modbus dengan input/output fisik.

### Mapping Input dan Internal Bit
- `%I0.0` -> `%M100`
- `%I0.1` -> `%M101`
- `%I0.5` -> `%M102`
- `%I0.3` -> `%M103`

Input digital ini dapat berasal dari sensor atau tombol fisik di PLC. Nilai-nilai ini disimpan ke dalam internal bit `%M100` hingga `%M103`.

### Mapping Output PLC
- `%M200` -> `%Q0.0`
- `%M201` -> `%Q0.1`
- `%M202` -> `%Q0.2`
- `%M203` -> `%Q0.3`

Internal coil `%M200` sampai `%M203` mengendalikan output fisik pada perangkat output PLC.

### Logika Komunikasi Modbus
PLC menggunakan dua blok komunikasi utama:
- `%WRITE_VAR0`
  - Digunakan untuk menulis 4 bit ke Modbus starting address `100`
  - Menyinkronkan data internal PLC dengan remote address Modbus `100-103`
- `%READ_VAR0`
  - Digunakan untuk membaca 4 bit dari Modbus starting address `200`
  - Menarik data dari remote address Modbus `200-203` ke PLC internal `%M200`-`%M203`

Kedua blok ini biasanya diaktifkan oleh coil `%M50` agar operasi baca/tulis terjadi sesuai kondisi yang diinginkan.

### Penjelasan `%M50`, `%M51`-`%M54`, dan `%M61`-`%M64`
- `%M50` adalah coil internal yang biasanya dijadikan sinyal `EXECUTE` untuk memicu blok fungsi komunikasi Modbus.
- `%M51` sampai `%M54` merupakan status output dari blok `%WRITE_VAR0`:
  - `%M51` = `DONE` (operasi tulis selesai)
  - `%M52` = `BUSY` (operasi sedang berjalan)
  - `%M53` = `ABORTED` (operasi dibatalkan)
  - `%M54` = `ERROR` (terjadi kesalahan saat tulis)
- `%M61` sampai `%M64` merupakan status output dari blok `%READ_VAR0`:
  - `%M61` = `DONE` (operasi baca selesai)
  - `%M62` = `BUSY` (operasi sedang berjalan)
  - `%M63` = `ABORTED` (operasi dibatalkan)
  - `%M64` = `ERROR` (terjadi kesalahan saat baca)

Status ini berguna untuk debugging dan memastikan bahwa blok fungsi Modbus berjalan dengan baik. Pada logika PLC, `%M50` mungkin dipakai sebagai pemicu utama, sedangkan `%M51`-`%M54` dan `%M61`-`%M64` memonitor hasil operasi.

### Alur Data PLC
1. PLC membaca input fisik `%I0.x`
2. Nilai dimasukkan ke internal bit `%M100` sampai `%M103`
3. `%WRITE_VAR0` menulis nilai-nilai tersebut ke Modbus address `100-103`
4. Aplikasi AI membaca `100-103` sebagai status PLC
5. Aplikasi AI menulis `200-203` berdasarkan gesture jari
6. `%READ_VAR0` membaca `200-203` dan memindahkannya ke `%M200`-`%M203`
7. Output fisik `%Q0.0` sampai `%Q0.3` menyala atau mati sesuai nilai tersebut

## Bagaimana MediaPipe Bisa Mendeteksi Jari
MediaPipe menggunakan model deteksi tangan yang mengidentifikasi titik-titik landmark di setiap jari dari gambar webcam. Program ini kemudian membandingkan posisi titik tertentu pada setiap jari untuk mengetahui apakah jari tersebut diangkat atau diluruskan.

Contoh deteksi finger di kode Python:
- Telunjuk: bandingkan landmark `8` (ujung jari) dengan `6` (sendi)
- Tengah: bandingkan landmark `12` dengan `10`
- Manis: bandingkan landmark `16` dengan `14`
- Kelingking: bandingkan landmark `20` dengan `18`

Jika ujung jari (`tip`) berada di atas sendi yang lebih rendah pada sumbu Y, maka jari dianggap terangkat. Inilah cara program menerjemahkan gesture tangan menjadi perintah logika untuk PLC.

## Tujuan Praktikum
- Menunjukkan integrasi PLC Schneider dengan AI menggunakan MediaPipe.
- Mempraktikkan komunikasi Modbus TCP antara laptop dan PLC.
- Menjalankan kontrol output PLC menggunakan gerakan jari sebagai input logika.

## Saran Narasi Video
- Jelaskan bahwa `192.168.1.50` adalah alamat PLC Schneider.
- Jelaskan bahwa `192.168.1.2` adalah alamat laptop AI.
- Tunjukkan bagaimana MediaPipe mendeteksi jari dan mengubahnya menjadi perintah Modbus.
- Tunjukkan bagaimana output PLC menyala sebagai hasil kontrol AI dan tampil di GUI.

## Catatan Penting
- Pastikan PLC dan laptop berada di subnet yang sama.
- Pastikan port Modbus `502` terbuka dan dapat diakses.
- Pastikan alamat IP pada PLC dan laptop sudah sesuai dengan yang digunakan di program.

---

README ini bisa langsung digunakan sebagai penjelasan praktikum untuk video Anda.