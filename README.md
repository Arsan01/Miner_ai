# Miner AI — Geotech Surrogate Workbench

Dashboard web untuk memperkirakan rentang faktor keamanan (FK) lereng batuan berbasis parameter Generalized Hoek–Brown. Model surrogate dilatih dari skenario solver Spencer dan dijalankan langsung di browser, tanpa server backend.

> Dashboard ini adalah alat bantu *screening* geometri awal. Hasilnya bukan pengganti analisis kestabilan lereng rinci dengan perangkat lunak geoteknik, data lapangan, dan pertimbangan insinyur geoteknik.

## Model aktif: Bundle v6

Bundle v6 memakai **Gaussian Process (GP)** sebagai model utama, dengan **MLP Quantile** dan **Quantile Random Forest (QRF)** sebagai pembanding. Ketiganya memperkirakan:

- **P10** — estimasi konservatif rentang FK;
- **P50** — estimasi tengah;
- **P90** — estimasi optimistis rentang FK.

Keputusan awal pada dashboard memakai aturan **P10 ≥ 1,30**, bukan hanya P50. Interval P10–P90 dikalibrasi secara conformal per strata, dengan koreksi kalibrasi `q` dibatasi tidak lebih kecil dari nol.

Dataset latih bundle v6 berisi **1.338 skenario** solver Spencer. Target model adalah `log(FK)`, dan UCS ditransformasikan dengan logaritma natural sebelum inferensi.

## Parameter masukan

| Simbol | Parameter | Satuan |
|---|---|---:|
| GSI | Geological Strength Index | – |
| UCS | Uniaxial compressive strength batuan utuh | MPa |
| mi | Konstanta material Hoek–Brown | – |
| γ | Berat isi massa batuan | kN/m³ |
| D | Faktor gangguan/disturbance | – |
| ru | Rasio tekanan pori | – |
| H | Tinggi lereng tunggal | m |
| α | Sudut muka lereng | ° |

## Domain keberlakuan

Model hanya dimaksudkan untuk kombinasi parameter di dalam kelompok litologi yang disampel saat pelatihan:

| Kelompok | GSI | UCS (MPa) | mi | γ (kN/m³) |
|---|---:|---:|---:|---:|
| Sangat lemah | 30–70 | 1–15 | 4–20 | 17–25 |
| Lemah | 30–60 | 10–80 | 5–20 | 18–25 |
| Sedang–kuat | 45–80 | 40–250 | 10–35 | 24–28 |

Seluruh kelompok memakai `D = 0–1`, `ru = 0–0,5`, `H = 10–100 m`, dan `α = 35–80°`.

Masukan di luar rentang tersebut, atau kombinasi yang berada di luar kelompok litologi latih walaupun tiap variabelnya tampak berada dalam rentang global, adalah ekstrapolasi dan tidak boleh diperlakukan sebagai prediksi yang tervalidasi.

## Asumsi dan batas model

- Massa batuan diperlakukan sebagai material Generalized Hoek–Brown ekuivalen yang homogen.
- Mekanisme yang diwakili adalah gelincir sirkular tunggal.
- Perlapisan, diskontinuitas dominan, dan keruntuhan terkendali struktur tidak dimodelkan secara eksplisit.
- Tekanan air pori hanya diwakili melalui `ru`, bukan muka air tanah eksplisit.
- Lereng yang dikaji adalah lereng tunggal, bukan keseluruhan *overall slope* multi-bench.
- Untuk lereng yang dikendalikan struktur, analisis kinematik/Dips tetap diperlukan.
- Untuk desain akhir, geometri dan parameter terpilih tetap harus diverifikasi dengan analisis limit equilibrium dan/atau metode numerik yang sesuai.

## Ringkasan evaluasi bundle v6

Evaluasi out-of-fold GP bundle v6 menghasilkan **MAE 0,110**, **PICP 81,5%**, dan lebar interval median **0,244**.

Pada kasus eksternal Slide2 dengan aturan kalibrasi konservatif `q ≥ 0`:

| Set kasus | MAE GP | PICP GP | Lebar interval median | Salah-aman |
|---|---:|---:|---:|---:|
| L01–L20 | 0,088 | 70,0% | 0,237 | 0 |
| V01–V30 | 0,147 | 66,7% | 0,218 | 0 |

Angka eksternal tersebut adalah hasil evaluasi terhadap kasus Slide2 yang tersedia, bukan jaminan akurasi untuk seluruh kondisi lapangan. Aturan `q ≥ 0` dipilih sebagai keputusan kalibrasi konservatif setelah evaluasi eksternal, sehingga statusnya dinyatakan terbuka di sini.

## Menjalankan dashboard

Dashboard adalah aplikasi statis. Jalankan server lokal dari folder repository:

```bash
python -m http.server 8000
```

Lalu buka:

```text
http://localhost:8000
```

Bundle v6 sudah menjadi model bawaan melalui `data/default_data.js`, jadi tidak perlu mengunggah file model secara manual untuk pemakaian normal. Dashboard tetap menyediakan fitur impor bundle JSON apabila model baru ingin diuji.

## Struktur repository

```text
.
├── index.html
├── script.js
├── style.css
├── README.md
└── data/
    ├── default_data.js
    └── sample_batch.csv
```

- `index.html` — antarmuka dashboard;
- `script.js` — inferensi GP, MLP, dan QRF di browser;
- `style.css` — tampilan dashboard;
- `data/default_data.js` — bundle model v6 bawaan;
- `data/sample_batch.csv` — contoh format masukan batch.

## Penulis

**Muhammad Sanjaya Ardy Wibowo**  
Teknik Pertambangan, Institut Teknologi Sumatera (ITERA)
