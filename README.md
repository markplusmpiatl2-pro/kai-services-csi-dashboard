# KAI Services CSI Dashboard

Dashboard Survei Kepuasan Pelanggan KAI Services, Semester I 2026 (B2C dan B2B).

## Membuka dashboard

Dashboard berupa satu file: [`index.html`](index.html). Semua data, gambar, dan script sudah ada di dalam file itu, jadi tidak perlu server atau koneksi ke sumber data lain.

- **Dari repo ini:** buka `index.html`, klik **Download raw file**, lalu buka file hasil unduhan di browser (Chrome, Edge, Safari, atau Firefox).
- **Lewat GitHub Pages:** kalau GitHub Pages diaktifkan untuk repo ini, dashboard bisa dibuka di `https://markplusmpiatl2-pro.github.io/kai-services-csi-dashboard/`.

## Isi dashboard

| Halaman | Isi |
|---|---|
| CSI Score Dashboard | CSI, skor Fisik dan Non-Fisik, CSI per product/branch, skor per sub-dimensi dan per atribut |
| Dissatisfaction Index | % penilaian atribut bernilai 1-3, atribut dengan dissatisfaction tertinggi, alasan puas dan tidak puas |
| Retensi, Loyalitas, Kepedulian & Akuisisi | Retention, Relationship, Partnership/Acquisition, Engagement, Customer Loyalty Index, skor per pernyataan |
| Net Promoter Score | NPS, promoter/passive/detractor, sebaran skor rekomendasi |
| Kompetitor, Keluhan & Klaim | KAI Services vs layanan pembanding, Customer Complaint Index, klaim, jenis kendala, penanganan keluhan |
| Importance Performance Analysis (IPA) | Matriks IPA per segmen B2C dan Mitra B2B |
| Brand Perception | Indeks Cost, Credibility, Credentials, skor per pernyataan B2C dan B2B |
| Profil Responden | Realisasi sampel dan profil responden B2C |

Filter di bagian atas: **segment**, **product**, **branch**, dan **dimension**. Setiap dropdown bisa memilih beberapa opsi sekaligus, memakai tombol **hanya** untuk memilih satu opsi, atau **Pilih semua**.

## Metode perhitungan

Angka mengikuti Final Report KAI Services CSI Semester I 2026:

- **CSI:** rata-rata atribut, lalu sub-dimensi, lalu dimensi. CSI = (Fisik + Non-Fisik) / 2. B2C = rata-rata tertimbang Segmen A, B, C. Overall = rata-rata B2C dan B2B.
- **Dissatisfaction Index:** % penilaian atribut bernilai 1-3. Kode 96 (tidak tahu/tidak berlaku) tidak dihitung.
- **Customer Loyalty Index:** rata-rata Retention, Relationship, Partnership/Acquisition, dan Engagement.
- **NPS:** % promoter (9-10) dikurangi % detractor (0-6).
- **Customer Complaint Index:** B2C = % tidak mengalami kendala [C2]; B2B = % tidak mengajukan komplain [D1].
- **Mitra KCIC** dihitung di Mitra Cleaning dan di Mitra Security/Outsourcing.

Data B2B masih sementara (15 dari 23 mitra).

Sumber: Survei Kepuasan Pelanggan KAI Services, Semester I 2026. Analisis MarkPlus.
