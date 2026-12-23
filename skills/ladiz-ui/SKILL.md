---
name: ladiz-ui
description: "Desain, implementasi, perbaikan, dan audit UI/UX aplikasi atau web. Gunakan untuk layar Flutter, dashboard, formulir, tata letak, aksesibilitas, bug visual, dan interaksi. Use for UI design, redesign, polish and review. Lewati tugas non-UI dan pertanyaan tentang konfigurasi skill."
---

# Ladiz UI

Jalankan alur ini sekali per permintaan. Sebutkan Ladiz UI saat mulai. Ikuti lingkup pengguna. Untuk saran atau audit saja, laporkan temuan tanpa mengubah berkas proyek. Jika layar dan tujuan belum jelas dari konteks, tanyakan keduanya.

Kelima modul berada di dalam paket ini. Baca panduan yang ditautkan pada setiap tahap. Gunakan salinan di sini sekalipun ada skill bernama sama di komputer. Jangan mencari, memasang, atau memanggil skill lain untuk menjalankan alur ini. Gunakan panduan sebagai bahan untuk satu hasil yang terpadu. Batasan pengguna dan proyek berlaku untuk seluruh tahap.

Semua tautan di bawah relatif terhadap direktori berkas ini. Di dalam setiap modul, acuan ke folder skill, skrip, panduan, dan perintah merujuk pada direktori yang memuat `GUIDE.md` modul itu. Pertahankan direktori kerja di proyek pengguna. Gunakan jalur absolut yang diapit tanda kutip untuk menjalankan skrip modul.

## 1. Tentukan arah desain

Baca [UI UX Pro Max](modules/ui-ux-pro-max/GUIDE.md). Kenali tujuan pengguna, platform, tema, dan komponen proyek. Gunakan Python 3 untuk menjalankan [pencarian lokal](modules/ui-ux-pro-max/scripts/search.py). Pilih `--design-system` untuk arah desain baru, `--domain` untuk masalah spesifik, dan `--stack flutter` untuk implementasi Flutter. Contoh pencarian dari PowerShell, dengan `$root` berisi direktori Ladiz UI:

```powershell
python -B -X utf8 "$root/modules/ui-ux-pro-max/scripts/search.py" "responsive layout constraints" --stack flutter
```

Pertahankan sistem desain yang sudah ada kecuali diminta menggantinya. Jangan menyimpan sistem kedua secara otomatis. Tanpa Python, baca panduan dan data relevan langsung di `modules/ui-ux-pro-max/data/`. Sebutkan bila pencarian tidak berjalan.

## 2. Rancang atau audit antarmuka

Baca [Impeccable](modules/impeccable/GUIDE.md). Gunakan panduan sesuai jenis pekerjaan. Periksa hierarki, keterbacaan, aksesibilitas, tata letak adaptif, dan kondisi memuat, kosong, atau gagal yang relevan.

Untuk perintah Impeccable, `<skill-base-dir>` berarti folder `modules/impeccable` di dalam Ladiz UI. Gunakan peluncur lokal `scripts/impeccable.cmd` di Windows atau `sh` dengan `scripts/impeccable` di macOS/Linux. Petunjuk jalur global yang dicetak alat juga merujuk ke modul ini. Bila mesin tidak tersedia, gunakan panduan lokal dan jelaskan batas pemeriksaan. Untuk Flutter, periksa sumber dan hasil render aplikasi di platform sasaran.

## 3. Tinjau interaksi

Baca [panduan Emil Kowalski](modules/emil-design-eng/GUIDE.md) saat pengguna menyebut `$ladiz-ui` atau `$ui-flow`, kecuali tahap ini dilewati atas permintaan pengguna. Dalam mode otomatis, gunakan untuk interaksi, gestur, animasi, atau transisi. Pastikan tindakan memberi umpan balik yang jelas. Tambahkan gerakan hanya bila membantu. Hormati preferensi pengurangan gerakan dan gunakan API platform proyek. Untuk Flutter, terapkan prinsipnya dengan widget dan Dart.

## 4. Terapkan perubahan secukupnya

Baca [Ponytail](modules/ponytail/GUIDE.md) sebelum edit pertama atau saat meninjau kode. Gunakan kembali komponen yang ada dan pertahankan perilaku di luar cakupan. Berlakukan arahan modul ini hanya selama tugas Ladiz UI.

## 5. Periksa hasil

Baca [Verification Before Completion](modules/verification-before-completion/GUIDE.md). Periksa perubahan sesuai lingkup dan aturan proyek. Bandingkan hasil render di ukuran layar yang relevan jika tersedia. Laporkan bukti analisis kode, uji interaksi, dan pemeriksaan visual secara terpisah jika dilakukan. Sebutkan apa yang belum dapat diverifikasi.
