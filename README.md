# Birds Swarm Simulation (NetLogo)

Simulasi kawanan burung (*birds swarm*) berbasis algoritma **Boids** menggunakan NetLogo 7.0.4 untuk merepresentasikan fenomena *bird murmuration*, yaitu pergerakan kolektif burung yang membentuk pola dinamis, bergerombol, berputar, dan berubah arah secara terkoordinasi.

## Menjalankan Simulasi

1. Buka file `birds_swarm_sim.nlogox` menggunakan NetLogo 7.0.4.
2. Tekan tombol **Setup** untuk menginisialisasi simulasi.
3. Tekan tombol **Go / Stop** untuk memulai atau menghentikan simulasi.
4. Atur parameter melalui slider dan switch yang tersedia.

## Aturan Perilaku

Simulasi menggunakan tiga aturan utama algoritma Boids:

| Aturan | Fungsi |
|---|---|
| Separation | Menjaga jarak antarburung untuk menghindari tabrakan. |
| Alignment | Menyesuaikan arah dan kecepatan terbang dengan burung-burung di sekitarnya. |
| Cohesion | Menjaga keterikatan dengan kelompok melalui kecenderungan bergerak menuju pusat massa lokal. |

Selain ketiga aturan utama tersebut, terdapat beberapa mekanisme tambahan untuk menghasilkan pergerakan yang lebih dinamis dan organik:

- **Topological Interaction:** Setiap burung hanya memperhatikan sejumlah tetangga terdekat, bukan seluruh burung dalam radius penglihatannya.
- **Field of View:** Interaksi hanya mempertimbangkan burung yang berada dalam radius dan sudut pandang tertentu.
- **Turn-Rate Smoothing:** Membatasi dan menghaluskan perubahan arah agar pergerakan tidak mendadak atau terlalu mekanis.
- **Individual Speed Variation:** Memberikan variasi kecepatan pada setiap burung.
- **Moving Roost:** Titik tarikan virtual yang bergerak mengikuti lintasan Lissajous untuk membantu membentuk dinamika dan pergerakan kelompok.
- **Noise:** Memberikan variasi acak kecil pada pergerakan individu.
- **Predator:** Elang yang dapat diaktifkan untuk memicu respons menghindar dan perubahan arah kawanan.

## Parameter Simulasi

### Slider

| Parameter | Rentang | Fungsi |
|---|---|---|
| `num-birds` | 100–3000 | Mengatur jumlah burung. Dapat diubah selama simulasi berjalan. |
| `flight-speed` | 0.2–2.5 | Mengatur kecepatan dasar terbang burung. |
| `vision-radius` | 2–20 | Mengatur radius penglihatan burung. |
| `separation-radius` | 0.5–6 | Menentukan jarak minimum yang digunakan dalam aturan separation. |
| `vision-angle` | 60–360° | Mengatur sudut pandang burung. |
| `max-neighbors` | 3–20 | Membatasi jumlah tetangga terdekat yang diperhatikan. |
| `separation` | 0–5 | Mengatur kekuatan aturan separation. |
| `alignment` | 0–5 | Mengatur kekuatan aturan alignment. |
| `cohesion` | 0–5 | Mengatur kekuatan aturan cohesion. |
| `max-turn` | 1–30°/tick | Membatasi perubahan arah maksimum setiap tick. |
| `noise` | 0–1 | Mengatur tingkat variasi acak pergerakan burung. |
| `roost-pull` | 0–1 | Mengatur kekuatan tarikan menuju moving roost. |

### Switch

| Switch | Fungsi |
|---|---|
| `trails?` | Mengaktifkan atau menonaktifkan jejak lintasan pergerakan burung. |
| `predator?` | Mengaktifkan atau menonaktifkan keberadaan elang sebagai predator. |

Tersedia juga tombol **Hapus Jejak** untuk menghapus seluruh jejak pergerakan yang telah digambar.

## Monitor Statistik

Simulasi menyediakan enam monitor untuk mengamati kondisi kawanan:

| Monitor | Fungsi |
|---|---|
| Burung | Menampilkan jumlah burung dalam simulasi. |
| Polarisasi | Mengukur tingkat keseragaman arah terbang kawanan. Nilai mendekati 1 menunjukkan arah yang semakin seragam. |
| Kecepatan rata2 | Menampilkan rata-rata kecepatan terbang seluruh burung dalam patch/tick. |
| Jarak tetangga | Menampilkan rata-rata jarak menuju tetangga terdekat sebagai indikator kepadatan kawanan. |
| Belokan rata2 | Menampilkan rata-rata besar perubahan arah burung dalam derajat/tick. |
| Burung terancam | Menampilkan jumlah burung yang berada dalam radius ketakutan predator. |

## Grafik Simulasi

Terdapat tiga grafik yang diperbarui selama simulasi berjalan:

1. **Polarisasi:** Menampilkan perubahan tingkat keseragaman arah terbang kawanan terhadap waktu (tick).
2. **Kecepatan Rata-rata:** Menampilkan perubahan rata-rata kecepatan terbang burung terhadap waktu.
3. **Jarak Tetangga Terdekat:** Menampilkan perubahan rata-rata jarak antarburung dengan tetangga terdekat terhadap waktu.