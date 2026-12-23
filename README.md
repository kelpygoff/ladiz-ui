# Ladiz UI

Ladiz UI menggabungkan lima skill Codex untuk merancang, mengimplementasikan, dan memeriksa UI. Gunakan satu perintah untuk pekerjaan Flutter atau web, mulai dari merapikan formulir sampai meninjau dashboard.

```text
$ladiz-ui Rapikan tabel penjualan agar mudah dibaca di ponsel dan desktop.
Pertahankan warna aplikasi, filter, dan urutan kolom.
```

## Instalasi

Siapkan Codex, Git, Node.js dengan `npx`, dan Python 3 untuk pencarian UI UX Pro Max. Jalankan perintah berikut di terminal untuk memasang Ladiz UI dan pintasan `$ui-flow` secara global.

```sh
npx skills add kelpygoff/ladiz-ui -g -a codex --skill ladiz-ui ui-flow
```

Repo ini berisi dua skill tersebut. Pasang pendukung yang belum tersedia dari masing-masing sumber.

```sh
npx skills add nextlevelbuilder/ui-ux-pro-max-skill -g -a codex --skill ui-ux-pro-max
npx skills add pbakaus/impeccable -g -a codex --skill impeccable
npx skills add emilkowalski/skills -g -a codex --skill emil-design-eng
npx skills add DietrichGebert/ponytail -g -a codex --skill ponytail
npx skills add obra/superpowers -g -a codex --skill verification-before-completion
```

Buka sesi Codex baru dan coba contoh di atas. Jika ada skill yang belum tersedia, Ladiz UI akan menyebutkannya dan melanjutkan tahap yang bisa dilakukan.

## Cara kerja

| Tahap | Peran |
| --- | --- |
| [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Mencari panduan untuk platform, komponen, grafik, atau sistem desain yang dibutuhkan. |
| [Impeccable](https://github.com/pbakaus/impeccable) | Menata hierarki, keterbacaan, aksesibilitas, dan kondisi layar saat data dimuat, kosong, atau gagal. |
| [Emil Kowalski](https://github.com/emilkowalski/skills/tree/main/skills/emil-design-eng) | Menilai respons interaksi, gestur, dan transisi. Pada Flutter, prinsipnya diterapkan melalui widget dan API Dart. |
| [Ponytail](https://github.com/DietrichGebert/ponytail) | Menggunakan kembali komponen yang ada dan menjaga perubahan kode tetap kecil. |
| [Verification Before Completion](https://github.com/obra/superpowers/tree/main/skills/verification-before-completion) | Memeriksa hasil dan membedakan bukti analisis kode, uji interaksi, dan pemeriksaan visual. |

Panggil `$ladiz-ui` atau `$ui-flow` untuk menyertakan tinjauan interaksi Emil. Dalam mode otomatis, Emil digunakan bila tugas menyangkut interaksi atau gerakan. Tinjauan dapat menyimpulkan bahwa layar sudah cukup jelas tanpa animasi tambahan.

## Aktivasi otomatis di Codex

Untuk memakai alur ini tanpa menyebut nama skill, tambahkan instruksi berikut ke [`AGENTS.md`](https://learn.chatgpt.com/docs/agent-configuration/agents-md). Gunakan `~/.codex/AGENTS.md` untuk seluruh proyek atau `AGENTS.md` di root satu proyek. Pertahankan instruksi yang sudah ada.

```md
Untuk tugas desain, implementasi, perbaikan, atau audit UI/UX aplikasi
dan web, baca dan gunakan skill ladiz-ui secara otomatis.
Ikuti batasan pengguna dan lewati alur ini untuk tugas non-UI.
```

Mulai sesi baru setelah mengubah instruksi. Contoh permintaan tanpa pintasan:

> Audit aksesibilitas formulir login di layar kecil. Laporkan temuan saja tanpa mengubah kode.

## Contoh lain

- `$ladiz-ui Perbaiki overflow pada dialog filter Flutter saat ukuran teks diperbesar.`
- `$ui-flow Tinjau transisi setelah pengguna menyimpan formulir. Pertahankan perilaku tombol kembali.`
