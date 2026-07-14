Saya sedang membuat proyek hardware menggunakan microkontroller ESP32 / Wemos D1 Mini dan Layar OLED SSD1306 ukuran 128x64 dengan jalur komunikasi I2C. Saya juga menghubungkan sebuah Push Button di Pin Digital (Gunakan INPUT_PULLUP).

Tolong buatkan kode Arduino C++ lengkap, siap pakai, dan interaktif yang bisa langsung saya jalankan di simulator Wokwi. 

Ketentuan Desain Visual Layar OLED (Tema: Mas Orbit Company):
1. Gaya Tampilan: Harus terlihat gritty, modern, sinematik, dan ala hacker (cyberpunk/dark).
2. Tampilan Awal (Splash Screen): Saat pertama kali menyala, buat animasi loading atau teks pembuka bertuliskan "MAS ORBIT CO." dengan dekorasi garis border kotak (drawRect) atau garis pembatas (drawLine) agar terlihat simetris dan rapi di resolusi 128x64.
3. Fungsi Tombol Interaktif: Saat Push Button ditekan, tampilan layar harus berubah ke "MENU UTAMA" atau mengaktifkan "CHAOS MODE" dengan indikator angka counter yang bertambah terus (+1) setiap kali tombol ditekan.
4. Kode harus rapi, menggunakan library Adafruit_SSD1306.h dan Wire.h, serta diberi komentar penjelasan di setiap baris kodingan penting agar mudah saya pelajari.

