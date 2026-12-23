# Ladiz UI

Satu skill Codex untuk merancang, mengimplementasikan, dan memeriksa antarmuka Flutter dan web. Kelima tahap sudah ada di dalam paket. Cukup pasang `ladiz-ui`.

## Instalasi

```sh
npx skills add kelpygoff/ladiz-ui -g -a codex --skill ladiz-ui
```

Jalankan perintah ini dengan Git dan Node.js yang menyediakan `npx`. Jika sudah memakai versi lama, pilih pembaruan `ladiz-ui` ketika diminta. Skill lain yang pernah dipasang boleh tetap ada. Buka sesi Codex baru dan coba permintaan berikut.

```text
$ladiz-ui Rapikan tabel penjualan agar mudah dibaca di ponsel dan desktop.
Pertahankan warna aplikasi, filter, dan urutan kolom.
```

## Apa yang tersedia

| Tahap | Contoh pekerjaan |
| --- | --- |
| UI UX Pro Max | Memilih pola tampilan, warna, tipografi, jenis grafik, dan panduan implementasi sesuai platform. |
| Impeccable | Menata urutan informasi dan memeriksa keterbacaan, aksesibilitas, tata letak, serta kondisi memuat, kosong, dan gagal. |
| Emil Kowalski | Menilai respons tombol, gestur, dan transisi. Untuk Flutter, gunakan komponen dan API Dart. |
| Ponytail | Menggunakan kembali komponen aplikasi dan membatasi perubahan kode sesuai kebutuhan. |
| Verification Before Completion | Memeriksa hasil dan melaporkan apa yang sudah diuji dan apa yang masih perlu diperiksa. |

Panggil `$ladiz-ui` untuk menyertakan tinjauan interaksi. Saat alur dipilih otomatis, tinjauan ini digunakan sesuai kebutuhan. Untuk audit saja, sebutkan batasnya dalam permintaan.

- `$ladiz-ui Audit aksesibilitas formulir login. Laporkan temuan saja tanpa mengubah kode.`
- `$ladiz-ui Perbaiki overflow pada dialog filter Flutter saat ukuran teks diperbesar.`
- `$ladiz-ui Tinjau respons tombol simpan saat koneksi lambat dan permintaan gagal.`

## Kebutuhan saat digunakan

- Pencarian lokal UI UX Pro Max menggunakan Python 3. Panduan dan tabel data tetap bisa dibaca langsung tanpa Python.
- Saat pertama dipakai, peluncur Impeccable dapat mengunduh mesin pemeriksa dari [rilis resminya](https://github.com/pbakaus/impeccable/releases/tag/engine-v0.1.35) dan memverifikasi checksum sebelum menyimpannya di cache. Tanpa akses ke mesin, Ladiz UI menggunakan panduan bawaan dan menjelaskan pemeriksaan yang terlewat.
- Pemeriksaan visual dan pengujian aplikasi memerlukan lingkungan proyek yang dapat menjalankan target tersebut.

Sumber, versi, dan lisensi setiap modul tersedia di [daftar atribusi](skills/ladiz-ui/modules/SOURCES.md).

## Aktivasi otomatis di Codex

Agar alur ini digunakan secara konsisten tanpa menyebut namanya, tambahkan instruksi berikut ke [`AGENTS.md`](https://learn.chatgpt.com/docs/agent-configuration/agents-md). Gunakan `~/.codex/AGENTS.md` untuk seluruh proyek atau `AGENTS.md` di direktori utama satu proyek. Pertahankan instruksi yang sudah ada.

```md
Untuk tugas desain, implementasi, perbaikan, atau audit UI/UX aplikasi
dan web, baca dan gunakan skill ladiz-ui secara otomatis.
Ikuti batasan pengguna dan lewati alur ini untuk tugas non-UI.
```

Mulai sesi baru setelah mengubah instruksi. Contohnya, tulis “Rapikan jarak dan hierarki judul halaman stok” tanpa menambahkan nama skill.

Pintasan lama `$ui-flow` tetap tersedia sebagai alias opsional bagi pengguna yang sudah memasangnya. Semua tahap dapat dijalankan dengan `$ladiz-ui` saja.
