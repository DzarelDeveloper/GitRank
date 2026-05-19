# GitRank

GitRank adalah aplikasi web berbasis Single Page Application (SPA) untuk menganalisis profil GitHub dan menghitung tingkat performa (Power Level) akun secara real-time. 

Dengan memanfaatkan GitHub REST API, aplikasi ini mengambil data publik pengguna—seperti jumlah repositori, total bintang (stargazers), pengikut, dan estimasi total komit. Data tersebut diolah untuk menentukan kelas developer (Archetype) serta peringkat (Tier) dari D hingga SSS.

Aplikasi ini juga dilengkapi fitur 1v1 Battle Mode untuk membandingkan statistik antara dua pengguna dengan efek visual dan suara bertema cyberpunk.

[Lihat Live Demo](https://dzareldeveloper.github.io/GitRank/)

---

## Tampilan Dashboard

Berikut adalah screenshot dashboard setelah menganalisis profil @DzarelDeveloper:

![GitRank Dashboard](screenshots/dashboard.png)

---

## Fitur Utama

- **Analisis Profil Real-time:** Menghitung skor kekuatan (Power Level) skala 0-100 dan menentukan peringkat (Tier D hingga SSS).
- **Pembagian Kelas (Archetype):** Mengelompokkan pengguna ke dalam 4 kategori berdasarkan statistik akun:
  - **Code Wizard:** Fokus pada kualitas kode (banyak bintang).
  - **Factory Machine:** Sangat produktif membuat proyek (banyak repositori).
  - **Social Hacker:** Memiliki jaringan kolaborasi yang luas (banyak pengikut).
  - **Rising Rookie:** Kelas awal bagi akun yang sedang berkembang.
- **Grafik Radar Dinamis:** Visualisasi matriks keahlian (Popularitas, Aktivitas, Dampak Kode, Dedikasi) menggunakan HTML5 Canvas murni.
- **1v1 Battle Mode:** Membandingkan statistik dua username dengan simulasi visual benturan laser di browser.
- **Efek Suara Sintetis (Web Audio API):** Efek suara retro (suara mengetik, hover, dan reveal) yang disintesis langsung menggunakan oscillator tanpa file audio eksternal.
- **QR Code Profil:** Membuat QR Code dinamis yang langsung mengarah ke tautan profil GitHub asli pengguna.
- **Dukungan Multibahasa:** Fitur pergantian bahasa instan (Bahasa Indonesia & Bahasa Inggris) tanpa memuat ulang halaman.

---

## Teknologi yang Digunakan

Aplikasi ini dibuat murni menggunakan teknologi bawaan browser (Vanilla) tanpa library atau dependensi pihak ketiga, sehingga ukuran file sangat ringan (< 80KB) dan loading sangat cepat:

- **HTML5:** Struktur semantik aplikasi.
- **CSS3:** Desain responsif, tema glassmorphism cyberpunk, dan animasi transisi.
- **JavaScript (ES6+):** Logika utama aplikasi dan pemrosesan data asinkron.
- **HTML5 Canvas API:** Menggambar grafik radar dan animasi partikel latar belakang secara native.
- **Web Audio API:** Mensintesis efek suara secara programmatic di browser.
- **GitHub REST API:** Sumber data utama profil pengguna.

---

## Cara Menjalankan secara Lokal

Aplikasi ini berjalan sepenuhnya di sisi klien (client-side), sehingga tidak memerlukan instalasi server atau konfigurasi rumit:

1. Klon repositori ini:
   ```bash
   git clone https://github.com/DzarelDeveloper/GitRank.git
   cd GitRank
   ```
2. Buka berkas `index.html` langsung di browser Anda, atau gunakan ekstensi VS Code seperti **Live Server** untuk kemudahan pengembangan.

---

## Sistem Klasifikasi

### Tabel Tingkatan Tier
Skor dihitung berdasarkan formula di `script.js` yang menggabungkan statistik pengikut (bobot 30), total bintang (bobot 40), dan jumlah repositori (bobot 30).

| Tier | Rentang Skor | Warna Representatif | Deskripsi |
| :---: | :---: | :---: | :--- |
| **`SSS`** | `95 - 100` | `#ff0055` (Pink) | **Legendary:** Performa luar biasa hampir di seluruh parameter statistik. |
| **`SS`** | `85 - 94` | `#fcee0a` (Kuning) | **Ultra Elite:** Memiliki keaktifan dan kontribusi yang sangat tinggi. |
| **`S`** | `75 - 84` | `#00f0ff` (Cyan) | **Elite:** Akun dengan optimasi profil yang sangat baik di GitHub. |
| **`A`** | `60 - 74` | `#00ff66` (Hijau) | **High Grade:** Berhasil mengumpulkan kontribusi yang solid. |
| **`B`** | `45 - 59` | `#bf00ff` (Ungu) | **Mid Grade:** Performa standar yang stabil dengan potensi berkembang. |
| **`C`** | `25 - 44` | `#ff9900` (Oranye) | **Initiate:** Profil yang sedang aktif mengeksplorasi proyek-proyek baru. |
| **`D`** | `0 - 24` | `#8b9bb4` (Abu-abu) | **Rookie:** Akun yang baru aktif atau jarang melakukan pembaruan di GitHub. |

### Tabel Kelas Developer (Archetype)

| Kelas | Syarat Algoritma | Karakteristik |
| :--- | :--- | :--- |
| **`CODE_WIZARD`** | `stars > (followers * 2)` DAN `stars > 50` | Fokus menghasilkan kode berkualitas tinggi yang disukai komunitas. |
| **`SOCIAL_HACKER`** | `followers > (stars * 2)` DAN `followers > 50` | Memiliki jangkauan kolaborasi dan interaksi pengikut yang luas. |
| **`FACTORY_MACHINE`** | `repos > 50` | Sangat produktif merilis proyek nyata dan repositori baru di GitHub. |
| **`RISING_ROOKIE`** | *Default / Else* | Akun yang sedang berkembang dan berpotensi naik kelas spesialisasi. |

---

## Lisensi

Proyek ini dilisensikan di bawah **MIT License**.
