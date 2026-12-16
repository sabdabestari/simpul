# Simpul (Sistem Manajemen Pesan Universal)

## 1. Gambaran Umum

Simpul adalah proyek aplikasi open-source pertama yang dirancang untuk menyatukan dan mengelola percakapan dari berbagai platform komunikasi dalam satu tempat. Aplikasi ini menghubungkan pesan dari:

- WhatsApp

- Telegram

- Email

- LinkedIn

- Instagram

- Threads

- X (Twitter)

- Facebook

- TikTok

## 2. Cakupan Platform & Roadmap

- Versi 1 (v1): Fokus pada pengembangan dan peluncuran di platform Web.

- Tahap Akhir: Tersedia secara penuh di platform Web dan Mobile.

## 3. Prinsip Performa & Arsitektur

- Cepat & Ringan: Dirancang agar berjalan cepat baik di sisi server maupun di browser (*client-side*).

- Minim Distraksi: Antarmuka bersih yang berfokus pada efisiensi pengelolaan pesan.

- Rencana Tech Stack: Menggunakan bahasa pemrograman Go atau Rust dengan framework Laravel.

## 4. Fitur Unggulan

- **Integrasi CLI Tersembunyi (*Headless*):** Menjalankan aplikasi terminal seperti Claude Code atau Gemini CLI secara tersembunyi di balik layar tanpa memunculkan jendela terminal.

- Streaming & Output Terstruktur: Mengirim perintah teks langsung ke CLI tersebut, lalu menangkap proses kerja dan jawabannya secara real-time (*live*) dalam format data yang rapi.

## 5. Alat Pengembang & Pengujian (*DevTools & Testing*)

- Menyediakan developer tools dan rangkaian pengujian (*testing*) bawaan.

- Berfokus pada pengujian performa untuk mengukur kecepatan eksekusi dan responsivitas aplikasi (*performance testing* / benchmarking).

## 6. Desain & Color Palette: MP076

### Daftar Warna

| Nama Warna | Kode HEX | Rasio Kontras | Karakteristik |

| :--- | :--- | :--- | :--- |

| Praxeti White | #F6F7ED | 19.45:1 | Putih gading lembut (*off-white*) dengan sedikit nuansa hangat/kehijauan |

| First Colors of Spring | #DBE64C | 15.44:1 | Hijau limau (*lime/chartreuse*) yang cerah dan energik |

| Midnight Mirage | #001F3F | 16.56:1 | Biru dongker sangat gelap (*deep navy*) |

| Mantis | #74C365 | 9.74:1 | Hijau daun cerah yang segar dan seimbang |

| Picture Book Green | #00804C | 5.01:1 | Hijau zamrud (*emerald/forest green*) yang pekat |

| Nuit Blanche | #1E488F | 8.83:1 | Biru indigo/royal yang dalam dan tegas |

### Penjelasan Peran Warna

- **Praxeti White (#F6F7ED) — Netral Terang (*Light Base*):** Memberikan ruang bernapas (*whitespace*) yang lebih nyaman di mata dibandingkan putih murni (#FFFFFF). Cocok sebagai latar belakang utama pada Day Mode atau warna teks utama pada Night Mode.

- **Midnight Mirage (#001F3F) — Netral Gelap (*Dark Base*):** Berperan sebagai fondasi gelap yang elegan dan profesional. Digunakan sebagai latar belakang utama di Night Mode atau sebagai warna teks utama (pengganti hitam pekat) di Day Mode.

- **First Colors of Spring (#DBE64C) — Aksen Utama (*High-Impact Accent*):** Warna paling mencolok yang berfungsi menarik perhatian (*focal point*). Ideal untuk tombol Call-to-Action (CTA), badge, highlight, atau elemen interaktif penting.

- **Nuit Blanche (#1E488F) — Warna Sekunder / Penyeimbang (*Secondary Surface & Brand*):** Menjadi jembatan visual antara biru gelap dan aksen hijau. Sangat efektif untuk surface (kartu/panel) di Night Mode, gradasi, tautan (*link*), atau identitas logo di Day Mode.

- **Picture Book Green (#00804C) — Aksen Fungsional Terang (*Accessible Green*):** Karena tingkat kepekatannya tinggi, warna ini aman digunakan sebagai teks beraksen, ikon, atau tombol sekunder di atas latar belakang terang (#F6F7ED).

- **Mantis (#74C365) — Aksen Pendukung & Status (*Supporting / Success*):** Memberikan kesan segar dan organik. Cocok untuk indikator status sukses, grafik/visualisasi data, elemen dekoratif, atau transisi gradasi menuju #DBE64C.

### Opsi Penerapan: Day Mode vs. Night Mode

#### ☀️ Day Mode (Light Mode)

Fokus pada tampilan yang bersih, segar, dan mudah dibaca dengan menghindari penggunaan #DBE64C sebagai teks di atas latar terang.

| Elemen UI | Warna Rekomendasi | Kode HEX | Catatan Penggunaan |

| :--- | :--- | :--- | :--- |

| Background Utama | Praxeti White | #F6F7ED | Dasar halaman agar tidak menyilaukan |

| Surface / Card | Putih Murni | #FFFFFF | Memberi elevasi halus di atas #F6F7ED |

| Teks Utama (Heading/Body) | Midnight Mirage | #001F3F | Kontras sangat tinggi dan tajam |

| Teks Sekunder / Link | Nuit Blanche | #1E488F | Jelas membedakan tautan dan sub-informasi |

| Primary CTA (Tombol) | First Colors of Spring | #DBE64C | Gunakan teks #001F3F di atasnya agar terbaca jelas |

| Secondary CTA / Aksen Teks | Picture Book Green | #00804C | Aman untuk tombol/label dengan teks putih #F6F7ED |

| Indikator Sukses / Tag | Mantis | #74C365 | Cocok untuk pill badge atau progress bar |

#### 🌙 Night Mode (Dark Mode)

Fokus pada kesan modern, kontras tinggi, dan aksen limau yang menonjol di atas warna biru malam.

| Elemen UI | Warna Rekomendasi | Kode HEX | Catatan Penggunaan |

| :--- | :--- | :--- | :--- |

| Background Utama | Midnight Mirage | #001F3F | Latar belakang utama yang dalam dan nyaman di mata |

| Surface / Card / Modal | Nuit Blanche | #1E488F | Memisahkan kontainer/kartu dari latar utama (opasitas bisa diturunkan ke 30–50% agar lebih kalem) |

| Teks Utama (Heading/Body) | Praxeti White | #F6F7ED | Keterbacaan maksimal tanpa efek halation berlebihan |

| Teks Aksen / Highlight | First Colors of Spring | #DBE64C | Sangat menonjol untuk angka penting, judul aksen, atau active state |

| Primary CTA (Tombol) | First Colors of Spring | #DBE64C | Padukan dengan teks gelap #001F3F |

| Secondary CTA / Status | Mantis | #74C365 | Lebih mudah terlihat di latar gelap dibandingkan #00804C |

| Subtle Accent / Border | Picture Book Green | #00804C | Cocok untuk border aktif, elemen latar, atau badge halus |

### Implementasi CSS Variables

```css

/* Day Mode (Default) */

:root {

  --bg-primary: #F6F7ED;       /* Praxeti White */

  --bg-surface: #FFFFFF;

  --text-primary: #001F3F;     /* Midnight Mirage */

  --text-secondary: #1E488F;   /* Nuit Blanche */

  --accent-primary: #DBE64C;   /* First Colors of Spring */

  --accent-on-primary: #001F3F;

  --accent-secondary: #00804C; /* Picture Book Green */

  --status-success: #74C365;   /* Mantis */

}

/* Night Mode */

[data-theme="dark"] {

  --bg-primary: #001F3F;       /* Midnight Mirage */

  --bg-surface: #1E488F;       /* Nuit Blanche */

  --text-primary: #F6F7ED;     /* Praxeti White */

  --text-secondary: #74C365;   /* Mantis */

  --accent-primary: #DBE64C;   /* First Colors of Spring */

  --accent-on-primary: #001F3F;

  --accent-secondary: #00804C; /* Picture Book Green */

  --status-success: #74C365;   /* Mantis */

}

```