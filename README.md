PENGEMBANGAN-SISTEM-LOG-KELUAR-MASUK-KAMPUS-MENGGUNAKAN-AI-DAN-FACE-REGOCNITION

absensi_del

Sistem Absensi & Log Keluar-Masuk Kampus Menggunakan AI dan Face Recognition

Proyek ini merupakan aplikasi mobile berbasis Flutter yang digunakan untuk melakukan registrasi wajah mahasiswa, scan masuk/keluar, serta cek status. Aplikasi terhubung dengan web server (Flask/PHP) untuk memproses pengenalan wajah dan menyimpan data ke database.

📱 Fitur Utama Aplikasi
1️⃣ Registrasi Wajah Mahasiswa

Mahasiswa memasukkan NIM, Nama, dan Prodi.

Sistem mengambil foto wajah melalui kamera HP.

Foto dikirim ke server untuk disimpan sebagai data training.

2️⃣ Scan Masuk / Scan Keluar

Kamera mendeteksi wajah secara real-time.

Server mencocokkan wajah menggunakan AI / DeepFace.

Data kedatangan atau kepulangan langsung tercatat di server.

3️⃣ Cek Status Kehadiran

Menampilkan apakah mahasiswa sudah:

✔️ Masuk

✔️ Keluar

❌ Belum hadir

4️⃣ Dashboard Web Server

Admin dapat melihat:

Data mahasiswa

Log masuk/keluar harian

Rekap laporan

Data foto wajah mahasiswa

🧠 Teknologi yang Digunakan
Frontend Mobile

Flutter 3.29.3

Camera plugin

HTTP client (API request)

MVVM (opsional)

Backend

Flask / PHP (opsional)

DeepFace (Face Recognition)

OpenCV

MySQL / MariaDB

Tools & Pendukung

GitHub

Android Studio / VSCode

phpMyAdmin

Postman

Dataset wajah mahasiswa

📂 Struktur Project (Flutter)
lib/

 ┣ models/
 
 ┣ pages/
 
 ┣ services/
 
 ┣ widgets/
 
 ┣ main.dart
 
assets/

 ┗ images/
 
android/

ios/

web/


⚙️ Cara Instalasi & Menjalankan Aplikasi
1. Clone Repository
git clone https://github.com/aldikurniawan2005/PENGEMBANGAN-SISTEM-LOG-KELUAR-MASUK-KAMPUS-MENGGUNAKAN-AI-DAN-FACE-RECOGNITION.git
cd absensi_del

2. Install Dependencies
flutter pub get

3. Jalankan Aplikasi
flutter run

🌐 Setup Backend Server (Flask)
1. Install dependencies
pip install flask deepface opencv-python numpy mysql-connector-python

2. Jalankan server
python app.py

3. Endpoint Utama
Endpoint	Method	Fungsi
/register-face	POST	Simpan wajah mahasiswa
/scan	POST	Deteksi masuk/keluar
/status/<nim>	GET	Cek status
🗄️ Struktur Database
Tabel: mahasiswa
Kolom	Tipe	Keterangan
id	int	Primary key
nim	varchar	Nomor Induk Mahasiswa
nama	varchar	Nama mahasiswa
prodi	varchar	Program studi
foto	text	path foto
Tabel: log_presensi
Kolom	Tipe	Keterangan
id	int	Primary key
nim	varchar	NIM mahasiswa
tanggal	date	Tanggal presensi
jam_masuk	time	Waktu masuk
jam_keluar	time	Waktu keluar
📝 Cara Menggunakan Aplikasi

Buka aplikasi → pilih Registrasi Wajah

Isi form → ambil foto wajah → kirim

Pilih Scan Kehadiran untuk masuk/keluar

Pilih Cek Status untuk melihat riwayat

📸 Screenshot Aplikasi (Tambahkan sendiri)

Form registrasi

Tampilan scan

Halaman status

Dashboard server

✨ Kontributor

Aldi Kurniawan – Developer Aplikasi & Backend

📄 Lisensi

Proyek ini dibuat untuk keperluan Proyek Akhir / Sistem Absensi Menggunakan AI.
