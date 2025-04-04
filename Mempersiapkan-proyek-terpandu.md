Modul ini adalah proyek terpandu di mana Anda menggunakan Visual Studio Code untuk mengembangkan asisten perjalanan kecerdasan buatan bukti konsep. Proyek ini menunjukkan bagaimana Semantic Kernel SDK dapat berinteraksi dengan model bahasa besar (LLM) untuk memproses dan mengambil informasi, dan mengintegrasikan kode asli untuk melakukan tugas khusus. Dalam proyek ini, Anda mengembangkan fungsionalitas untuk membantu pengguna dengan rencana perjalanan mereka. Mari kita mulai dengan menyiapkan lingkungan pengembangan Anda!

# Ikhtisar proyek

Dalam proyek ini, Anda menerapkan apa yang Anda pelajari tentang Semantic Kernel SDK. Proyek AI Travel Agent menggunakan Visual Studio Code untuk mensimulasikan agen perjalanan yang melakukan tugas seperti rekomendasi tujuan, konversi mata uang, dan lainnya. Proyek ini menunjukkan bagaimana Semantic Kernel SDK dapat digunakan untuk membuat agen kecerdasan buatan yang dapat mengotomatiskan tugas kustom.

# Setup

Gunakan langkah-langkah berikut untuk mempersiapkan latihan Proyek Terpandu:

Anda harus menginstal Visual Studio Code dan .NET Framework 8.0 untuk menyelesaikan langkah-langkah ini. Anda mungkin juga perlu menginstal ekstensi Visual Studio Code C# Dev Kit.


1. Buka Visual Studio Code.
2. Di bawah bagian Visual Studio Code Start, pilih Kloning Repositori Git.
3. Di bilah URL, masukkan https://github.com/MicrosoftLearning/APL-2005-Guided-Project.git
4. Di File Explorer, buat folder baru di lokasi yang mudah ditemukan dan diingat, seperti folder di Desktop Anda.
5. Klik tombol Pilih sebagai Tujuan Repositori.
   Anda harus masuk ke GitHub agar berhasil mengkloning proyek.
6. Buka proyek di Visual Studio Code.
7. Di Explorer, klik kanan folder AITravelAgent/Starter dan klik Buka di Terminal Terintegrasi
8. Perluas folder Starter
9. Buka file appsettings.json dan perbarui nilainya dengan modelId, titik akhir, dan kunci API Azure OpenAI Services Anda.

JSON
```
{
    "modelId": "gpt-35-turbo-16k",
    "endpoint": "",
    "apiKey": ""
}
```

10. Di Explorer, klik kanan folder Starter dan klik Buka di Terminal Terintegrasi.

Sekarang Anda siap untuk memulai latihan Proyek Terpandu. Semoga sukses!




