# MCS101 Modul 12 — Divide and Conquer Interactive Lab

Website interaktif Divide and Conquer berdasarkan Modul 12 MCS101 Topics in Programming.

Fitur: Merge Sort, Minimum dan Maksimum, Convex Hull, Closest Pair, serta konversi desimal ke biner melalui pembagian dengan delapan. Masing-masing menyediakan timeline Divide/Conquer/Combine, kontrol play/pause dan langkah maju/mundur, input pengguna, pseudocode, dan visualisasi hasil.

Buka `divide-and-conquer.html` (dengan `divide-app.js` dan `divide-style.css` dalam direktori yang sama).

Simulator Decrease and Conquer pada `index.html` dipertahankan.

Pengujian: `node tests/algorithms.test.js` (Node.js). Untuk GitHub Pages, pastikan repository disetel ke Settings → Pages → Deploy from branch `main` root.

Catatan pedagogis: Convex Hull menggunakan monotone chain untuk combine, bukan upper/lower tangents optimal; Closest Pair mengurut ulang strip di tiap tingkat. Hasil benar namun runtime implementasi pedagogis dapat lebih tinggi daripada versi Divide and Conquer optimal.

Referensi: Modul 12 MCS101, bagian 3.1–3.2; Materi 12 slide 7–12.