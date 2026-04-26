# ⚡ EventOps AI — Sistem Cerdas Kepanitiaan

Aplikasi web cerdas untuk membantu Koordinator Lapangan (Korlap) dan Panitia Acara Kampus dalam mengambil keputusan kritis secara cepat. Dibangun menggunakan Web Statis (HTML, JS, Tailwind CSS) dengan pendekatan antarmuka Glassmorphism.

🔗 **Live Demo:** [Link GitHub Pages Kamu Nanti Akan Ditaruh Disini]

---

## 🎯 Fitur Utama

* **Sistem Pakar (Diagnosis Lapangan):** SOP Digital berbasis aturan (*rule-based*) untuk menanggapi kendala teknis, pengisi acara, dan massa secara *real-time*.
* **Sistem Fuzzy (Dynamic Pricing):** Penentuan persentase diskon tiket/flash sale secara otomatis berdasarkan logika linguistik sisa kuota dan tenggat waktu.
* **UI/UX Premium:** Antarmuka bergaya *Dark Mode* & *Glassmorphism* yang elegan dan responsif.
* **Zero Dependencies:** Berjalan sepenuhnya di sisi *client* (Browser) tanpa memerlukan instalasi *backend* atau *database*.

---

## 🧮 Implementasi Logika Fuzzy

Sistem ini menggunakan inferensi logika Fuzzy sederhana (pendekatan *Weighted Average*) untuk menentukan nilai diskon tiket (maksimal 50%).

### a. Variabel Input (Antecedent)
* **Sisa Kuota Tiket:** `[0 - 100]` %
* **Sisa Waktu (H- Acara):** `[0 - 30]` Hari

### b. Variabel Output (Consequent)
* **Rekomendasi Diskon:** `[0 - 50]` %

### c. Aturan Logika (Rules)
* **IF** hari masih jauh (> 20 hari) **AND** kuota tiket sedikit (< 30%), **THEN** Diskon = 0%.
* **IF** hari sangat dekat (<= 3 hari) **AND** kuota masih banyak (> 60%), **THEN** Diskon = Maksimal (50%).
* Kondisi di antara nilai ekstrem tersebut akan dihitung secara linear menggunakan rasio pembobotan: `(Skor Kuota * 0.6) + (Skor Waktu * 0.4)`.

---

## 🔍 Implementasi Sistem Pakar

Menggunakan metode **Forward Chaining** sederhana dengan pohon keputusan (*Decision Tree*) berbasis `if-else` bertingkat.

| Kategori Kendala | Detail Spesifik | Output Solusi Keputusan |
| :--- | :--- | :--- |
| **Teknis** | Mic/Audio Mati | Ganti mic kabel, MC maju ke depan panggung (*ice breaking*). |
| **Teknis** | Listrik Padam | Aktifkan Genset (SLA 3 Menit), nyalakan senter HP ke arah massa. |
| **Acara** | Guest Star Telat | Band pendamping perpanjang setlist 2 lagu. |
| **Acara** | Rundown Molor | Potong sambutan VIP, coret 1 lagu penampil lokal. |
| **Massa** | Overcapacity | Tutup gate registrasi, arahkan massa ke area layar proyektor luar. |
| **Massa** | Barikade Ricuh | Hentikan musik, imbau massa mundur 3 langkah, medis *standby*. |

---

## 🛠️ Tech Stack

| Kategori | Teknologi |
| :--- | :--- |
| **Frontend** | HTML5, JavaScript (ES6) |
| **Styling** | Tailwind CSS v3 (via CDN) |
| **Font & Icon** | Google Fonts (Inter), FontAwesome 6 |
| **Hosting** | GitHub Pages |
https://github.com/Dikas03/H1D024077_PraktikumKB_Responsi1
