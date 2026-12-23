---
name: ladiz-ui
description: "Desain, implementasi, perbaikan, dan audit UI/UX aplikasi atau web. Gunakan untuk layar Flutter, dashboard, formulir, tata letak, aksesibilitas, bug visual, dan interaksi. Use for UI design, redesign, polish and review. Lewati tugas non-UI dan pertanyaan tentang konfigurasi skill."
---

# Ladiz UI

Jalankan alur ini sekali untuk tugas yang diminta. Sebutkan Ladiz UI secara singkat saat mulai. Untuk saran atau audit saja, berikan temuan tanpa mengubah berkas. Bila belum ada tugas atau target yang jelas dari percakapan, tanyakan layar dan hasil yang diinginkan.

Baca dan terapkan `SKILL.md` tiap skill di bawah ketika mencapai tahapnya. Gunakan lokasi yang terdaftar di Codex atau `~/.agents/skills/<nama-skill>/SKILL.md`. Hormati batasan pengguna, platform, dan konvensi proyek. Jika ada skill yang tidak tersedia, sebutkan dan lanjutkan bagian yang bisa dikerjakan.

1. **UI UX Pro Max** (`ui-ux-pro-max`). Kenali tujuan layar, platform, tema, dan komponen yang ada. Pakai `scripts/search.py` dari folder skill tersebut. Pilih `--design-system` untuk arah desain baru, `--domain` untuk masalah spesifik, dan `--stack flutter` untuk implementasi Flutter. Pertahankan tema proyek kecuali pengguna meminta perubahan. Hindari menyimpan sistem desain kedua secara otomatis.
2. **Impeccable** (`impeccable`). Gunakan rekomendasi yang cocok untuk merancang, merapikan, atau mengaudit layar. Perhatikan hierarki, keterbacaan, aksesibilitas, tata letak adaptif, dan keadaan memuat, kosong, atau gagal yang relevan.
3. **Emil Kowalski** (`emil-design-eng`). Jika pengguna memanggil `$ladiz-ui` atau `$ui-flow` secara eksplisit, sertakan tinjauan interaksi kecuali diminta melewatinya. Dalam mode otomatis, pakai untuk tugas yang melibatkan interaksi, gestur, animasi, atau transisi. Tambahkan gerakan hanya bila membantu tugas pengguna. Hormati preferensi pengurangan gerakan. Terapkan prinsip Emil dengan API platform proyek, misalnya widget Flutter dan Dart.
4. **Ponytail** (`ponytail`). Saat menulis atau meninjau kode, gunakan perubahan terkecil yang memenuhi tujuan. Terapkan sejak sebelum edit pertama dan gunakan kembali komponen proyek.
5. **Verification Before Completion** (`verification-before-completion`). Periksa hasil sesuai lingkup dan aturan proyek. Tinjau hasil render di ukuran layar relevan jika tersedia. Bedakan bukti dari analisis kode, uji interaksi, dan pemeriksaan visual. Laporkan hasil dan bagian yang belum bisa diperiksa.
