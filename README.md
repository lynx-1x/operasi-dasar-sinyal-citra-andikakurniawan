# Operasi Dasar Sinyal dan Citra
Mata Kuliah: Pengolahan Sinyal Digital  
Nama	   : Andika Kurniawan YUlianto  
NIM	   : 452024611046

---

## Deskripsi Project
Eksperimen berbasis Python untuk mengimplementasikan dan menganalisis operasi dasar pada sinyal 1D dan citra 2D, meliputi:
- Penjumlahan** sinyal dan citra
- Penggeseran** (time shift / translasi)
- Amplifikasi** (scaling)
- Uji Sistem Linier** (homogenitas & additivitas)
- Analisis HOTS** dan studi kasus image blending

---

## Library yang Digunakan
```
numpy
matplotlib
Pillow (PIL)
scipy
```

---

## Cara Menjalankan Notebook
1. Clone repository:
   ```bash
   git clone https://github.com/[username]/operasi-dasar-sinyal-citra.git
   cd operasi-dasar-sinyal-citra
   ```
2. Install dependensi:
   ```bash
   pip install -r requirements.txt
   ```
3. Jalankan Jupyter Notebook:
   ```bash
   jupyter notebook notebook/operasi_sinyal_citra.ipynb
   ```
4. Jalankan semua sel secara berurutan (Run All).

---

## Struktur Folder
```
operasi-dasar-sinyal-citra/
├── notebook/
│   └── operasi_sinyal_citra.ipynb   ← Notebook utama
├── images/
│   ├── citra1.jpg                   ← Citra input 1
│   ├── citra2.jpg                   ← Citra input 2
│   ├── A1_sinyal_diskrit.png
│   ├── A2_penjumlahan.png
│   ├── A3_penggeseran.png
│   ├── A4_amplifikasi.png
│   ├── B1_citra_asli.png
│   ├── B2_penjumlahan_citra.png
│   ├── B3_penggeseran_citra.png
│   ├── B4_amplifikasi_citra.png
│   ├── C1_homogenitas.png
│   ├── C2_additivitas.png
│   ├── C3_linier_vs_nonlinier.png
│   └── D2_image_blending.png
├── report/
│   └── laporan.pdf                  ← Laporan PDF
├── README.md
└── requirements.txt
```

---

## Ringkasan Hasil Eksperimen

| Bagian | Operasi | Hasil Utama |
|--------|---------|-------------|
| A.1 | Sinyal Diskrit | x1=sin(0.5πn), x2=unit step (n≥5) |
| A.2 | Penjumlahan | DC offset +1 pada n≥5, amplitudo [0,2] |
| A.3 | Penggeseran | k>0 = delay, k<0 = advance |
| A.4 | Amplifikasi | α=0.5 attenuasi, α=2 perkuat, α=-1 inversi |
| B.2 | Penjumlahan Citra | Clipping vs Normalisasi berbeda signifikan |
| B.3 | Translasi Citra | Area kosong muncul, objek berpindah |
| B.4 | Amplifikasi Citra | α>1 lebih terang, α<1 lebih gelap |
| C.1 | Homogenitas T1 | ✅ Terpenuhi — selisih = 0 |
| C.2 | Additivitas T1 | ✅ Terpenuhi — selisih = 0 |
| C.3 | Linier vs Non-Linier | T1=2x → Linier; T2=x² → Non-Linier |

---

## Kesimpulan Singkat
Operasi penjumlahan, penggeseran, dan amplifikasi adalah primitif dari hampir semua sistem DSP modern. Sistem linier (T=2x) memenuhi homogenitas dan additivitas, menjadikannya dapat dianalisis dengan prinsip superposisi. Sistem non-linier (T=x²) gagal kedua syarat akibat munculnya cross-term. Pemahaman ini menjadi fondasi untuk mempelajari konvolusi, filtering, dan transformasi Fourier.
