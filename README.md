# QIRA'ATI — Latihan Maharah Qira'ah

Website latihan membaca dan memahami 20 teks bahasa Arab.

## Fitur
- 20 bacaan dalam tiga tingkat: **Mudah, Sedang, dan Sulit**.
- Judul setiap bacaan ditampilkan dalam bahasa Arab dan terjemahan Indonesia.
- Setiap bacaan memiliki satu ilustrasi utuh yang diperbesar dan dipertajam agar tampil lebih jelas.\n- Musik latar instrumental bergaya game 8-bit/chiptune tanpa lirik, dengan volume yang diperbesar dan tombol Musik untuk mematikan atau menyalakan. Efek bunyi klik dan bunyi khusus untuk jawaban benar/salah. Website mencoba memutar otomatis; browser tertentu membatasi autoplay bersuara sampai interaksi pertama pengguna.
- Ringkasan bahasa Indonesia yang dapat dibuka sebagai bantuan memahami bacaan.
- Lima soal pilihan ganda ditampilkan pada halaman bacaan yang sama.
- Empat pilihan jawaban unik untuk setiap soal. Pengecoh dibuat dari bank opsi umum, bukan mengambil kunci jawaban bacaan lain.
- Setiap jawaban benar bernilai 20 poin; total poin kumulatif disimpan di `localStorage` browser.
- Riwayat hasil latihan, tampilan harakat, dan kosakata.

## Menjalankan secara lokal
Buka `index.html` melalui browser atau jalankan server statis dari folder ini, misalnya:

```bash
python -m http.server 8000
```

Kemudian buka `http://localhost:8000`.

## Deploy ke Vercel
Unggah isi folder proyek ini ke repository GitHub dan hubungkan repository tersebut ke Vercel. Konfigurasi `vercel.json` sudah disertakan.

## Catatan penyimpanan poin
Poin kumulatif dan riwayat disimpan pada browser/perangkat pengguna menggunakan `localStorage`. Data tidak otomatis tersinkron antarperangkat atau browser.
