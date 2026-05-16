# 🤖 Bot Telegram BMN BPS

Bot Telegram interaktif yang berfungsi sebagai pusat bantuan/tanya-jawab otomatis seputar BMN (Barang Milik Negara) BPS. Bot ini membaca database pertanyaan dan jawaban secara real-time langsung dari Google Sheets. Jika pertanyaan tidak ditemukan di database, bot akan mengarahkan pengguna secara otomatis ke WhatsApp Admin melalui tautan khusus.

Proyek ini juga dilengkapi dengan server web mikro menggunakan Flask agar bot dapat terus berjalan 24/7 di layanan cloud hosting tanpa terkena suspend akibat idle.

---

## ✨ Fitur Utama

* Integrasi Google Sheets: Menjawab pertanyaan pengguna secara otomatis berdasarkan data yang diambil langsung dari Google Sheets (format CSV publik).
* Pencarian Berbasis Kata Kunci: Mendukung pencarian kata kunci fleksibel (bisa mendeteksi beberapa variasi kata kunci yang dipisahkan dengan koma).
* Fallback ke WhatsApp Admin: Jika pertanyaan tidak terdaftar di database, bot otomatis memberikan tautan khusus yang langsung mengarah ke chat WhatsApp Admin.
* Web Server Flask (Keep-Alive): Menyediakan endpoint web (/) untuk mencegah bot mengalami sleeping/idle saat dideploy di hosting gratisan.

---

## 🛠️ Prasyarat & Library (requirements.txt)

Sebelum menjalankan proyek ini, pastikan Anda menggunakan Python 3.8+ dan menginstal pustaka berikut yang tertera di requirements.txt:

1. pyTelegramBotAPI: Library utama untuk menghubungkan skrip Python dengan Telegram Bot API (menggunakan modul telebot).
2. flask: Framework web mikro untuk membuat server HTTP sederhana agar bot tetap aktif di server hosting.
3. pandas: Library analisis data yang digunakan untuk membaca dan memproses data dari URL Google Sheets (CSV) secara cepat.

---

## ⚙️ Cara Instalasi & Menjalankan

### 1. Clone Repositori
Buka terminal atau command prompt, lalu jalankan perintah berikut:
> git clone [https://github.com/Moonats/bot-tele-render.git](https://github.com/Moonats/bot-tele-render.git)
> cd bot-tele-render

### 2. Instal Dependensi
Instal semua library yang dibutuhkan langsung dari file requirements.txt dengan perintah:
> pip install -r requirements.txt

### 3. Pengaturan Environment Variables
Bot ini menggunakan variabel lingkungan (os.environ) untuk menjaga keamanan token dan port server. Sebelum menjalankan bot, atur variabel tersebut di terminal Anda:

* Windows (Command Prompt):
  > set BOT_TOKEN=MASUKKAN_TOKEN_BOT_TELEGRAM_KAMU
  > set PORT=8080

* Linux / macOS / Git Bash:
  > export BOT_TOKEN="MASUKKAN_TOKEN_BOT_TELEGRAM_KAMU"
  > export PORT=8080

### 4. Jalankan Bot
Jalankan file utama bot menggunakan perintah:
> python main.py

Jika berhasil, Anda akan melihat log ini di terminal Anda:
> Bot BMN BPS Berjalan...
> * Running on [http://0.0.0.0:8080](http://0.0.0.0:8080)

---

## 📊 Format Struktur Google Sheets

Agar fungsi get_manual_data() di dalam bot dapat membaca data dengan benar, pastikan lembar kerja (Google Sheets) Anda di-publish sebagai CSV dan memiliki header kolom persis seperti berikut:

| pertanyaan | jawaban |
| :--- | :--- |
| cara pinjam laptop, pinjam aset | Silakan ajukan permohonan melalui aplikasi internal BMN... |
| kontak, nomor telepon | Anda bisa menghubungi bagian umum di ekstensi 1234. |

💡 Tips Kata Kunci: Anda bisa memasukkan beberapa kata kunci sekaligus di kolom pertanyaan dengan memisahkannya menggunakan tanda koma ( , ). Bot akan otomatis memecah dan memeriksa setiap kata kunci tersebut secara fleksibel.

---

## 🌐 Kustomisasi Kode (main.py)
* Mengubah Sumber Data: Ganti isi variabel SHEET_CSV_URL dengan tautan CSV Google Sheets Anda sendiri.
* Mengubah Nomor WhatsApp Admin: Cari baris wa_admin = "628xxxxxxxx" di dalam main.py dan ganti dengan nomor WhatsApp Admin Anda yang aktif

---

## 🔗 Ekosistem & Tautan Platform

Proyek ini dibangun dan dijalankan menggunakan kombinasi beberapa platform berikut:

1. GitHub Repository ([https://github.com](https://github.com)
   * Fungsi: Tempat penyimpanan kode sumber (source code) proyek secara terpusat, manajemen versi kode, dan sebagai jembatan untuk proses deployment otomatis (CI/CD) ke server hosting.
2. Render Cloud Hosting ([https://dashboard.render.com](https://dashboard.render.com)
   * Fungsi: Platform tempat bot dideploy dan dijalankan secara live di server cloud. Render membaca kode dari GitHub dan menjalankan server web Flask secara otomatis agar bot selalu aktif.
3. Cron-Job.org Dashboard ([https://console.cron-job.org](https://console.cron-job.org)
   * Fungsi: Layanan otomatisasi untuk memicu (ping) URL Flask Render Anda secara berkala (misalnya setiap 5-14 menit). Ini digunakan sebagai mekanisme Keep-Alive agar server gratisan di Render tidak masuk ke mode tidur (spin down/idle).

---

## 📝 Lisensi
Proyek ini dibuat untuk kebutuhan internal BPS dan bersifat Open Source di bawah lisensi MIT.
