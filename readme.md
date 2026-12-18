# Tes Performa Kognitif & Fokus (30 Soal)

Aplikasi web interaktif *single-file* (`tes_kognitif_fokus.html`) untuk mengukur **akurasi dan kecepatan reaksi (*reaction time*)** pada 3 dimensi kognitif secara seimbang. Dibangun 100% menggunakan HTML, CSS, dan Vanilla JavaScript tanpa *library* eksternal maupun *backend*.

---

## 🌐 Live Demo (GitHub Pages)

> **Link Demo:** [`https://abiyorf-1167.github.io/teskognitiffokus/tes_performa_kognitif_fokus_30_soal.html`](https://abiyorf-1167.github.io/teskognitiffokus/tes_performa_kognitif_fokus_30_soal.html)  

---

## ✨ Fitur Utama

- **Bank 150 Soal Unik (Proporsional):** Setiap sesi tes secara acak mengambil **30 soal** (menggunakan *Fisher-Yates shuffle*):
  - **10 soal Logika & Pola** *(dari bank 50 soal)*
  - **10 soal Atensi & Memori Kerja** *(dari bank 50 soal, termasuk animasi titik bergerak di Canvas)*
  - **10 soal Kontrol Impuls & Persepsi** *(dari bank 50 soal, termasuk Stroop Test, arah panah vs teks, dan aturan terbalik)*
- **Format Boolean + Pencatatan Waktu Reaksi:** Setiap soal memiliki 2 pilihan jawaban cepat dengan pengukuran waktu reaksi dalam **milidetik (ms)** menggunakan `performance.now()`.
- **Profil Performa Otomatis:** Menggabungkan metrik **Akurasi** dan **Kecepatan Rata-rata** ke dalam 4 kategori (*Cepat & Akurat*, *Akurat & Terukur*, *Impulsif / Terburu-buru*, dan *Perlu Fokus / Kelelahan*).
- **Riwayat Percobaan *In-Memory*:** Menyimpan seluruh percobaan (*Attempt #1, #2, dst.*), rata-rata skor kumulatif, rata-rata waktu reaksi, dan **Tren** perbandingan terhadap percobaan sebelumnya. Data otomatis ter-reset ketika halaman di-*refresh* (tanpa `localStorage`).
- **Ramah Desktop & Mobile (UX Optimal):**
  - **Desktop:** Mendukung pintasan keyboard (`←` / `A` untuk opsi kiri, `→` / `D` untuk opsi kanan).
  - **Mobile (`<= 640px`):** Tombol jawaban *sticky* di bagian bawah layar (*thumb zone*), bebas *tap delay* (`touch-action: manipulation`), Canvas responsif, dan tabel riwayat dapat di-*scroll* horizontal.

---

## 📁 Struktur Repositori

```text
NAMA-REPO/
├── README.md                  # Dokumentasi proyek & panduan demo
└── tes_kognitif_fokus.html    # Aplikasi web utama (single-file)
```

*(Tips: Jika Anda ingin demo langsung terbuka di root URL `https://abiyorf-1167.github.io/teskognitiffokus/` tanpa mengetik nama file, Anda bisa mengganti nama `tes_kognitif_fokus_30_soal.html` menjadi `index.html`.)*

---

## 🚀 Cara Mengaktifkan Live Demo di GitHub Pages

1. **Upload** file `tes_kognitif_fokus_30_soal.html` dan `README.md` ke repositori GitHub Anda (branch `main`).
2. Buka tab **Settings** di repositori GitHub tersebut.
3. Di menu sebelah kiri, pilih **Pages**.
4. Pada bagian **Build and deployment** → **Source**, pilih **Deploy from a branch**.
5. Pada bagian **Branch**, pilih **`main`** dan folder **`/ (root)`**, lalu klik **Save**.
6. Tunggu sekitar 1–2 menit, lalu akses URL GitHub Pages yang muncul di bagian atas halaman tersebut.

---

## 💻 Menjalankan Secara Lokal

Cukup *download* atau *clone* repositori ini, lalu klik dua kali file `tes_kognitif_fokus_30_soal.html` untuk membukanya langsung di browser modern (Chrome, Firefox, Edge, Safari) tanpa perlu instalasi *server* tambahan.

```bash
git clone https://github.com/abiyorf-1167/teskognitiffokus.git
cd NAMA-REPO
```

---

## ⚠️ Disclaimer Ilmiah

Aplikasi ini dibuat untuk tujuan **edukasi, latihan fokus, dan eksplorasi performa kognitif sesaat**—**bukan alat diagnosis medis ADHD maupun tes skor IQ klinis resmi**.

- **ADHD** berkaitan dengan regulasi perhatian, kontrol impuls, dan fungsi eksekusi (*executive function*), bukan ukuran kecerdasan rendah.
- **IQ** mengukur kapasitas kognitif seperti penalaran logis dan pemrosesan pola. Keduanya dapat terjadi secara bersamaan (*twice-exceptional / 2e*).
- Hasil tes sangat dipengaruhi oleh faktor situasional seperti kualitas tidur, kelelahan, stres, dan distraksi lingkungan.

---

## 📄 Lisensi

Proyek ini bebas digunakan, dimodifikasi, dan dibagikan untuk keperluan belajar maupun non-komersial.
