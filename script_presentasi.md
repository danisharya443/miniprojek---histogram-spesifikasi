# Script Presentasi: Histogram Spesifikasi Lengkap - Pengolahan Citra Digital

## Slide 1: Judul

**\"Halo semuanya! Selamat pagi/siang. Hari ini saya akan mempresentasikan aplikasi web interaktif untuk Histogram Matching atau Histogram Spesifikasi dalam Pengolahan Citra Digital.\"**

_(Tunggu applause atau anggukan)_

## Slide 2: Apa itu Histogram Matching?

**\"Sebelum kita mulai, mari kita pahami dulu apa itu Histogram Matching.\"**

- Histogram Matching adalah teknik untuk **mentransfer karakteristik histogram** dari satu gambar (source) ke gambar lain (target)
- Tujuannya: **membuat distribusi intensitas piksel source mirip dengan target**
- Digunakan untuk **normalisasi citra**, **koreksi pencahayaan**, dan **enhancement**
- **Matematis**: Matching CDF (Cumulative Distribution Function) source ke target

**\"Bayangkan kita punya foto gelap, kita bisa membuatnya mirip foto terang tanpa merusak detail.\"**

## Slide 3: Demo Aplikasi

**\"Sekarang, mari kita lihat aplikasi yang saya buat. Ini fully client-side, pure HTML/CSS/JavaScript.\"**

1. **Upload Gambar Source** (gambar yang akan diubah)
2. **Upload Gambar Target** (gambar reference)
3. **Klik 'Proses Histogram Matching'**

_(Demo live: upload 2 gambar berbeda, proses, tunjukkan hasil)_

**\"Lihat! Gambar kiri (source) sekarang punya karakteristik mirip gambar kanan (target)!\"**

## Slide 4: Hasil Visual

**\"Ini hasil lengkap yang ditampilkan aplikasi:\"**

```
┌─────────────────┬─────────────────┬──────────────────┐
│   Gambar Asli   │  Gambar Target  │   Hasil Matching │
│                 │                 │                  │
└─────────────────┴─────────────────┴──────────────────┘
```

**\"Visualisasi ini sangat membantu memahami transformasi yang terjadi.\"**

## Slide 5: Statistik Histogram

**\"Aplikasi juga menampilkan statistik lengkap:\"**

| Statistik   | Asli  | Target | Hasil |
| ----------- | ----- | ------ | ----- |
| **Mean**    | 120.5 | 180.2  | 178.9 |
| **Std Dev** | 45.2  | 32.1   | 33.4  |
| **Median**  | 118   | 182    | 180   |

**\"Lihat bagaimana statistik hasil mendekati target! Ini bukti suksesnya matching.\"**

## Slide 6: Visualisasi Histogram Grayscale

**\"Sekarang perhatikan histogram grayscale:\"**

```
3 Histogram:
├── Asli (biru)     → Distribusi gelap
├── Target (merah)  → Distribusi terang
└── Hasil (hijau)   → Sangat mirip target!
```

**\"Histogram hasil hampir identik dengan target. Perfect match!\"**

## Slide 7: Histogram RGB Channel

**\"Tidak hanya grayscale, aplikasi juga menampilkan per channel RGB:\"**

```
Red Channel:
├── Asli:   [███░░░░░░░░░░░] 45k px
├── Target: [░░░░░░░░███░░░] 78k px
└── Hasil:  [░░░░░░░░███░░░] 77k px ✓
```

_(Serupa untuk Green & Blue)_

**\"Semua channel RGB berhasil di-matching!\"**

## Slide 8: Cumulative Distribution Function (CDF)

**\"Ini bagian paling penting: CDF Comparison.\"**

```
CDF Plot:
├── Asli:   Naik lambat (gelap)
├── Target: Naik cepat (terang)
└── Hasil:  Identik dengan target!
```

**\"CDF hasil overlay sempurna dengan target. Ini inti dari algoritma Histogram Specification.\"**

## Slide 9: Lookup Table (Mapping)

**\"Bagaimana mapping dilakukan? Lewat Lookup Table ini:\"**

| Nilai Asli | CDF Asli | CDF Target | Nilai Baru | Frek. |
| ---------- | -------- | ---------- | ---------- | ----- |
| **0**      | 0.00     | 0.00       | **12**     | 150   |
| **64**     | 0.35     | 0.36       | **112**    | 2.3k  |
| **128**    | 0.72     | 0.71       | **189**    | 1.8k  |
| **255**    | 1.00     | 1.00       | **255**    | 89    |

**\"Setiap piksel asli dipetakan ke nilai baru berdasarkan CDF matching.\"**

## Slide 10: Perbandingan Detail

**\"Analisis per rentang intensitas (0-255):\"**

| Rentang | Freq Asli | Freq Target | Freq Hasil | % Perubahan  |
| ------- | --------- | ----------- | ---------- | ------------ |
| 0-31    | 12.5k     | 2.1k        | 2.3k       | **-81.6%** ✓ |
| 128-159 | 8.2k      | 15.4k       | 15.1k      | **+84.1%** ✓ |
| 224-255 | 1.2k      | 8.9k        | 8.7k       | **+625%** ✓  |

**\"Distribusi frekuensi berubah drastis sesuai target!\"**

## Slide 11: Algoritma Step-by-Step

**\"Ini 4 langkah utama algoritma:\"**

```
1. Konversi Grayscale (0.299R + 0.587G + 0.114B) ✓
2. Hitung Histogram [0-255] → Frekuensi ✓
3. Hitung CDF → Normalisasi [0-1] ✓
4. Mapping: min|CDF_source(i) - CDF_target(j)| ✓
```

**\"Pure JavaScript, real-time, zero server needed!\"**

## Slide 12: Fitur Khusus Aplikasi

**\"Fitur unggulan aplikasi saya:\"**

✅ **Real-time preview** saat upload  
✅ **6 jenis visualisasi** (histogram, CDF, RGB, table)  
✅ **Statistik lengkap** (mean, stddev, median)  
✅ **Download hasil** PNG  
✅ **Responsive design** mobile-friendly  
✅ **Zero dependencies** - pure vanilla JS

**\"Bukan hanya tool, tapi educational platform!\"**

## Slide 13: Kelebihan & Limitasi

**\"Kelebihan:\"**

- ✅ Cepat (client-side)
- ✅ Visualisasi komprehensif
- ✅ Gratis & open source

**\"Limitasi:\"**

- ❌ Hanya grayscale matching
- ❌ Resolusi dibatasi canvas (~500px preview)
- ❌ Tidak support batch processing

## Slide 14: Kesimpulan

**\"Kesimpulan:\"**

1. ✅ **Histogram Matching berhasil diimplementasikan** dengan sukses
2. ✅ **Visualisasi lengkap** memudahkan pemahaman
3. ✅ **Aplikasi web praktis** untuk education & research
4. ✅ **Future work**: Color histogram, batch processing, API

**\"Terima kasih atas perhatiannya! Ada pertanyaan?\"**

_(Q&A session)_

---

**Tips Presentasi:**

- **Durasi**: 10-12 menit
- **Demo**: Siapkan 2 gambar kontras (gelap vs terang)
- **Practice**: Demo harus smooth!
- **Backup**: Screenshot hasil jika internet lambat
- **Engage**: Tanya audience \"Siapa yang pernah coba histogram matching?\"
