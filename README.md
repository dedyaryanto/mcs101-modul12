# MCS101 Modul 12 — Interactive Decrease & Conquer Lab

Website interaktif untuk materi **Decrease and Conquer** dan perbandingannya dengan **Divide and Conquer** pada mata kuliah MCS101 Topics in Programming (Modul 12, Universitas Esa Unggul).

## Simulasi

1. **Decrease by a Constant** — perpangkatan rekursif `a^n = a × a^(n-1)`.
2. **Decrease by a Constant Factor** — binary search, mereduksi interval pencarian menjadi sekitar setengah.
3. **Decrease by a Variable Size** — algoritma Euclid `gcd(a,b) = gcd(b, a mod b)`; termasuk penyederhanaan pecahan.
4. **Perbandingan Divide and Conquer** — merge sort dengan animasi divide, conquer, combine.

## Fitur

- Kontrol **Jalankan/Jeda**, **Maju**, **Mundur**, **Reset**, dan **Contoh lain**.
- Slider kecepatan animasi, jejak eksekusi yang dapat diklik, pseudocode tersorot, metrik, penjelasan, dan kompleksitas.
- Validasi input (termasuk array terurut untuk binary search), tema gelap/terang/sistem, tampilan responsif.
- Semua fungsi berjalan sepenuhnya di browser tanpa build tools, framework atau API eksternal.

## Menjalankan

Buka `index.html` langsung pada browser atau jalankan server statis lokal, misalnya `python3 -m http.server 8000` dan kunjungi `http://localhost:8000`.

## Publikasi GitHub Pages

Di repository GitHub, buka **Settings → Pages → Build and deployment → Deploy from a branch**, pilih `main` dan `/ (root)` lalu **Save**. URL Pages yang diharapkan setelah konfigurasi dan deployment adalah `https://dedyaryanto.github.io/mcs101-modul12/`.

## Rujukan materi

- *2026 Modul 12 MCS101 — Topics in Programming*, terutama bagian 3.3 (hal. 8–9).
- *2026 Materi 12 MCS101 — Topics in Programming*, terutama slide 14–16.

Simulasi Merge Sort disertakan sebagai pembanding agar perbedaan pola rekursi kedua strategi lebih mudah dipahami.