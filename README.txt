README.TXT - SISTEM INFORMASI PENYAKIT TANAMAN (SIMPENAN)

1. DESKRIPSI PROYEK
Proyek ini adalah pengembangan antarmuka pengguna (User Interface) untuk sistem SIMPENAN. Fokus utama praktikum adalah migrasi dari CSS konvensional ke framework Tailwind CSS untuk menciptakan desain modern, responsif, dan berkarakter. Proyek mencakup tiga halaman utama: Login, Register, dan Forgot Password dengan tema visual "Neubrutalism" dan tata letak split-screen.

2. TEKNOLOGI YANG DIGUNAKAN
* HTML5: Sebagai struktur dasar halaman web.
* Tailwind CSS (via CDN): Framework CSS untuk proses styling yang cepat dan responsif.
* Google Fonts (Poppins): Font utama untuk menjaga estetika tipografi.
* JavaScript: Digunakan untuk logika interaksi dan validasi formulir.

3. STRUKTUR FILE
* login.html: Halaman masuk sistem.
* register.html: Halaman pendaftaran akun baru.
* forgot-password.html: Halaman pemulihan kata sandi.
* Banner1.jpg: Aset gambar utama untuk identitas sistem.

--------------------------------------------------------------------------------

4. PENJELASAN KODE

HTML
1. Struktur & Framework (<head>)
* <!DOCTYPE html> & <html lang="id">: Menetapkan standar HTML5 dan penggunaan Bahasa Indonesia sebagai bahasa utama.
* <script src="https://cdn.tailwindcss.com">: Memanggil Tailwind CDN agar semua class desain bisa digunakan langsung tanpa file CSS terpisah.
* <link href="https://fonts.googleapis.com/css2?family=Poppins...">: Mengambil font Poppins untuk menjaga konsistensi visual dari praktikum sebelumnya.

2. Layout Split-Screen (<body>)
* flex flex-col md:flex-row: Mengatur tampilan agar bertumpuk di HP, namun membagi layar menjadi dua sisi di laptop.
* md:w-5/12 (Sisi Kiri): Area branding sistem SIMPENAN dengan warna hijau khas pertanian.
* md:w-7/12 (Sisi Kanan): Area interaksi utama yang menampung formulir input.

3. Komponen Form Autentikasi
* id="guestForm", id="registerForm", id="forgotForm": ID unik agar setiap form dapat dikendalikan secara spesifik oleh JavaScript.
* <input type="...">: Menangkap data teks, email, atau password dari pengguna secara aman.
* <button type="submit">: Tombol untuk memicu aksi pengiriman data atau masuk ke sistem.

TAILWIND CSS (Styling)
1. Custom Patterns & Base
* .bg-dot-pattern: Kode CSS internal untuk membuat pola titik-titik pada latar belakang agar desain tidak terlihat kosong.
* font-black: Memberikan ketebalan teks maksimal (900) pada judul agar terlihat tegas dan profesional.

2. Gaya Neubrutalism
* border-4 border-black: Penggunaan garis tepi hitam tebal untuk memberikan karakter desain yang kuat.
* translate-x-3 translate-y-3: Teknik pergeseran elemen untuk menciptakan efek bayangan kaku (hard shadow).
* shadow-[4px_4px_0px_0px_rgba(0,0,0,1)]: Custom shadow Tailwind untuk memperkuat kesan desain neubrutalism pada tombol.

3. Utilitas Warna & Interaksi
* bg-[#00ffaa] & text-[#27ae60]: Menggunakan kode warna asli dari praktikum sebelumnya untuk menjaga identitas SIMPENAN.
* focus:bg-[#00ffaa]: Memberikan efek perubahan warna pada kotak input saat mulai diketik oleh pengguna.
* active:translate-x-1: Memberikan efek visual seolah tombol tertekan secara fisik saat diklik.

JAVASCRIPT
1. Inisialisasi (DOMContentLoaded)
* Memastikan seluruh elemen visual sudah dimuat sempurna oleh browser sebelum logika skrip dijalankan.

2. Pemilihan Elemen (getElementById)
* Menghubungkan variabel JavaScript dengan elemen HTML berdasarkan ID yang telah dibuat (seperti guestForm dan nama).

3. Event Handling (addEventListener)
* submit: Mengawasi tindakan pengguna saat menekan tombol pengiriman data.
* event.preventDefault(): Mengunci halaman agar tidak melakukan refresh otomatis saat data sedang diproses.

4. Logika Validasi & Output
* .value.trim(): Mengambil data input dan membersihkan spasi kosong yang tidak disengaja di awal atau akhir teks.
* if (namaUser !== ""): Percabangan logika untuk memeriksa keabsahan isi kotak input sebelum diproses.
* alert(): Menampilkan pesan sambutan interaktif sebagai bukti keberhasilan masuk ke sistem SIMPENAN.
