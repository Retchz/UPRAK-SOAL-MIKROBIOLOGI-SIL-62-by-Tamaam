# Bab 12 — Kuantifikasi: Angka Paling Mungkin (MPN) & Hitungan Mikroskopik Langsung (Hemasitometer)

[← Bab 11](11-hitungan-cawan-dan-turbidimetri.md) · [README](../README.md) · [Alat lab →](../alat-bahan/alat-laboratorium.md)

> Latihan angka: [`hitungan/latihan-hitungan.md`](../hitungan/latihan-hitungan.md#5-mpn).

## Ringkasan

### MPN (*Most Probable Number*, Angka Paling Mungkin)
- **Apa itu:** metode menghitung mikroba yang **jumlahnya sedikit** dalam sampel menggunakan **media cair**.
- **Yang dihitung:** **bakteri koliform / koliform fekal** dalam produk industri: **AMDK** (air minum dalam kemasan), daging olahan, susu, dll.
- **Kenapa MPN:** koliform mudah dideteksi **di media cair melalui pembentukan gas**, dibanding di media padat.
- **Hasil:** dinyatakan dalam **kombinasi pola positif–negatif**; perkiraan jumlah bakteri dibaca dari **Tabel MPN**. Desain praktikum: **seri 3 tabung (3-3-3)**.

**Prosedur (slide):**
1. **Pengenceran serial:** sampel air → 1 mL ke **LP1** → 1 mL LP1 ke **LP2** → 1 mL LP2 ke **LP3**. Tiap tabung LP berisi **9 mL NaCl 0,85%** (LP = larutan pengencer). LP1 = 10⁻¹, LP2 = 10⁻², LP3 = 10⁻³.
2. **1 mL dari LP1 → LS1, LS2, LS3**; **1 mL LP2 → LS4–LS6**; **1 mL LP3 → LS7–LS9**. Tiap tabung berisi **10 mL LSTB** + tabung Durham.
3. Inkubasi (literatur: 35 °C, 24–48 jam), amati.
- **LSTB (*Lauryl Sulfate Tryptose Broth*):** standar **uji penduga pertama (*presumptive test*)** karena **sensitif** dan **mengandung laktosa**. (*Literatur:* lauril sulfat menghambat bakteri non-koliform/Gram positif.)
- **Positif:** **media keruh dan terbentuk gas** pada tabung Durham. **Negatif:** media tidak berubah dan tidak ada gas.
- Tahap lanjutan *(literatur)*: **uji penegas** (*confirmed*: BGLB untuk koliform, EC broth 44,5 °C untuk koliform fekal) → **uji pelengkap** (*completed*: EMB agar, *E. coli* hijau metalik).
- **Tujuan *enrichment* (pengayaan) di media cair sebelum MPN:** **memperbanyak sel bakteri target** yang jumlahnya sedikit (atau sel yang terluka/stres) agar **cukup untuk terdeteksi**, sekaligus menekan mikroba non-target (media selektif).

**Rumus (slide):**
$$\text{MPN/mL} = \frac{\text{Nilai MPN (tabel)} \times \dfrac{1}{\text{pengenceran tabung tengah}}}{100}$$

> Versi teks: **MPN/mL = [nilai tabel × (1 / pengenceran tabung tengah)] ÷ 100**
Contoh slide: kombinasi **3-2-1** (10⁻¹, 10⁻², 10⁻³) → tabel **150** → 150 × (1/10⁻²) / 100 = **150 MPN/mL = 1,5 × 10² MPN/mL**.

**Kelebihan / kekurangan MPN** *(literatur)*: sensitif untuk jumlah sangat rendah, cocok untuk sampel cair/keruh, bisa selektif untuk koliform; **tetapi** hanya **perkiraan statistik** (selang kepercayaan lebar), butuh banyak tabung, media, dan waktu.

### Hemasitometer (hitungan mikroskopik langsung)
- **Metode:** menghitung sel **secara langsung** dengan **hemasitometer** di bawah mikroskop.
- **Hemasitometer:** alat menghitung jumlah sel secara manual, seperti **khamir dan darah**; **tidak direkomendasikan untuk bakteri** (terlalu kecil, bergerak). **Hati-hati, mahal!**
- Konsentrasi terlalu tinggi → **diencerkan 10–100×**.
- **Kelemahan:** **tidak dapat membedakan sel hidup dan mati** → hasilnya **hitungan total sel** dalam populasi. (*Literatur:* pewarna biru metilen/trypan blue dapat dipakai untuk membedakan sel mati.)
- Sampel: **suspensi khamir**, diteteskan **0,1–0,5 mL** (sedikit) ke tepi kaca penutup, masuk ke ruang hitung secara kapiler.

**Bagian hemasitometer Neubauer (slide):** **penyangga kaca penutup**, **tempat meletakkan sampel**, **ruang hitung** (2 buah, atas & bawah), **kaca penutup**. Tulisan pada alat: **Depth / Tiefe 0,100 mm** (kedalaman ruang hitung) dan **0,0025 mm²** (luas kotak terkecil); "Neubauer improved".

| Kotak | Ukuran sisi | Luas | Volume (× 0,1 mm) |
|---|---|---|---|
| Kotak besar (sudut, merah muda di slide) | 1 mm | **1 mm²** | 0,1 mm³ = 10⁻⁴ mL |
| **Kotak sedang** (kuning; 25 buah di kotak tengah) | 0,2 mm | **0,04 mm²** | 0,004 mm³ = 4 × 10⁻⁶ mL |
| **Kotak kecil** (biru; 16 per kotak sedang) | 0,05 mm | **0,0025 mm²** | 0,00025 mm³ = 2,5 × 10⁻⁷ mL |

- **Kotak tengah (1 mm²) = 25 kotak sedang = 25 × 16 = 400 kotak kecil.**
- **Kenapa kotak tengah?** **Standar perhitungan konsentrasi sel global (Neubauer Improved) → aturan baku.**
- Yang dihitung: **5 kotak sedang** (4 sudut + 1 tengah dari kotak tengah) = **80 kotak kecil = 0,2 mm²**.

**Aturan menghitung (slide):**
| Boleh dihitung | Tidak boleh dihitung |
|---|---|
| Sel **di dalam** kotak | Sel menyentuh **garis kanan** |
| Sel menyentuh **garis kiri** | Sel menyentuh **garis bawah** |
| Sel menyentuh **garis atas** | |

**Contoh slide:** 49 + 116 + 60 + 96 + 45 = **366 sel** → total luasan 0,0025 × 80 = **0,2 mm²** → 366/0,2 = **1.830 sel/mm²** → volume suspensi = 1 mm² × 0,1 mm = 0,1 mm³ → 1.830/0,1 = **18.300 sel/mm³** → × 1.000 (1 mL = 1.000 mm³) = **1,83 × 10⁷ sel/mL**.
**Rumus cepat:** **sel/mL = (jumlah sel / jumlah kotak kecil) × 4 × 10⁶ × faktor pengenceran** → 366/80 × 4×10⁶ = 1,83 × 10⁷ ✔.

---

## A. Pilihan Ganda

1. Metode MPN digunakan untuk menghitung mikroba yang …
   - A. Jumlahnya sangat banyak  B. Jumlahnya sedikit, menggunakan media cair  C. Hanya khamir  D. Hanya sel mati  E. Membentuk spora
2. Kelompok bakteri yang umumnya dihitung dengan MPN pada AMDK adalah …
   - A. *Bacillus*  B. Koliform / koliform fekal  C. *Staphylococcus*  D. Bakteri asam laktat  E. Khamir
3. Media uji penduga pada praktikum MPN adalah …
   - A. BGLB  B. EMB  C. LSTB  D. NB  E. TSB
4. LSTB dipakai sebagai uji penduga karena …
   - A. Mengandung glukosa dan nigrosin  B. Sensitif dan mengandung laktosa  C. Berwarna biru  D. Mengandung agar 2%  E. Murah
5. Tabung MPN dinyatakan positif bila …
   - A. Media jernih tanpa gas  B. Media keruh dan ada gas di tabung Durham  C. Terbentuk zona bening  D. Media hitam  E. Ada cincin merah
6. Isi setiap tabung larutan pengencer pada MPN praktikum adalah …
   - A. 1 mL NaCl 0,85%  B. 9 mL NaCl 0,85%  C. 10 mL LSTB  D. 9,9 mL akuades  E. 5 mL NB
7. Volume LSTB pada setiap tabung adalah …
   - A. 1 mL  B. 5 mL  C. 9 mL  D. 10 mL  E. 20 mL
8. Kombinasi tabung positif 3-2-1 dengan nilai tabel 150 dan pengenceran tengah 10⁻² memberikan …
   - A. 1,5 MPN/mL  B. 15 MPN/mL  C. 150 MPN/mL  D. 1.500 MPN/mL  E. 15.000 MPN/mL
9. Tujuan *enrichment* sebelum MPN adalah …
   - A. Mensterilkan sampel  B. Memperbanyak sel target agar dapat terdeteksi  C. Membunuh koliform  D. Mewarnai sel  E. Mengurangi gas
10. Hemasitometer tidak direkomendasikan untuk menghitung …
    - A. Khamir  B. Sel darah  C. Bakteri  D. Spora fungi  E. Sel ragi
11. Kedalaman ruang hitung hemasitometer Neubauer adalah …
    - A. 0,01 mm  B. 0,1 mm  C. 1 mm  D. 0,0025 mm  E. 0,2 mm
12. Luas satu kotak kecil pada hemasitometer adalah …
    - A. 1 mm²  B. 0,04 mm²  C. 0,0025 mm²  D. 0,2 mm²  E. 0,1 mm²
13. Jumlah kotak kecil di kotak tengah hemasitometer adalah …
    - A. 16  B. 25  C. 80  D. 400  E. 1000
14. Sel yang menyentuh garis berikut **tidak** dihitung …
    - A. Garis atas  B. Garis kiri  C. Garis kanan  D. Di dalam kotak  E. Semua dihitung
15. Total luas 5 kotak sedang (80 kotak kecil) adalah …
    - A. 0,02 mm²  B. 0,2 mm²  C. 2 mm²  D. 0,04 mm²  E. 0,08 mm²
16. Kelemahan hitungan hemasitometer adalah …
    - A. Butuh inkubasi lama  B. Tidak membedakan sel hidup dan mati  C. Butuh media selektif  D. Hanya menghitung sel hidup  E. Tidak memakai mikroskop
17. Jika suspensi sel terlalu padat untuk dihitung di hemasitometer, sebaiknya …
    - A. Langsung dihitung  B. Diencerkan 10–100×  C. Dipanaskan  D. Diwarnai Gram  E. Ditambah agar
18. Tulisan 0,0025 mm² pada hemasitometer merepresentasikan …
    - A. Kedalaman ruang hitung  B. Luas kotak besar  C. Luas kotak kecil (terkecil)  D. Volume total  E. Tebal kaca penutup

<details>
<summary><b>🔑 Kunci PG</b></summary>

| No | Jawaban | No | Jawaban |
|---|---|---|---|
| 1 | B | 10 | C |
| 2 | B | 11 | B |
| 3 | C | 12 | C |
| 4 | B | 13 | D |
| 5 | B | 14 | C |
| 6 | B | 15 | B |
| 7 | D | 16 | B |
| 8 | C | 17 | B |
| 9 | B | 18 | C |
</details>

## B. Isian Singkat

1. Kepanjangan MPN: ……
2. Fungsi tabung Durham pada MPN: ……
3. Desain tabung MPN di praktikum: …… seri × …… tabung.
4. LP singkatan dari ……, berisi ……
5. Uji MPN pertama dengan LSTB disebut uji …… (*…… test*).
6. Rumus MPN/mL menurut slide: ……
7. Kombinasi 3-1-0 (tabel = 43), pengenceran 10⁻¹/10⁻²/10⁻³ → MPN/mL = ……
8. Tiga produk industri yang diuji koliform: ……
9. Dua jenis sel yang biasa dihitung dengan hemasitometer: ……
10. Nama hemasitometer standar: ……
11. Volume suspensi di atas 1 mm² = …… mm³.
12. Konversi 1 mL = …… mm³.
13. Kotak tengah dibagi menjadi …… kotak sedang, tiap kotak sedang …… kotak kecil.
14. Volume sampel khamir yang diteteskan: …… mL.
15. Sel menyentuh garis …… dan …… dihitung; garis …… dan …… tidak.

<details>
<summary><b>🔑 Kunci Isian</b></summary>

1. *Most Probable Number* (Angka Paling Mungkin)
2. Menampung gas hasil fermentasi laktosa (penanda positif)
3. 3 seri × 3 tabung (3-3-3)
4. Larutan pengencer; 9 mL NaCl 0,85%
5. Penduga (*presumptive*)
6. MPN/mL = [nilai MPN tabel × (1/pengenceran tabung tengah)] / 100
7. 43 × (1/10⁻²)/100 = 43 MPN/mL
8. AMDK, daging olahan, susu
9. Khamir, sel darah
10. Neubauer improved
11. 0,1 mm³
12. 1.000 mm³
13. 25; 16
14. 0,1–0,5 mL
15. kiri & atas (dihitung); kanan & bawah (tidak)
</details>

## C. Benar / Salah

1. MPN cocok untuk sampel dengan jumlah mikroba sangat tinggi tanpa pengenceran.
2. Positif MPN = media keruh dan terdapat gas di tabung Durham.
3. Nilai MPN diperoleh dari tabel berdasarkan kombinasi tabung positif.
4. Hemasitometer dapat membedakan sel hidup dan sel mati tanpa pewarna.
5. Kotak tengah hemasitometer berluas 1 mm².
6. Sel yang menyentuh garis kanan ikut dihitung.
7. LSTB mengandung laktosa.
8. Hasil MPN merupakan nilai pasti, bukan perkiraan statistik.
9. Kedalaman ruang hitung hemasitometer adalah 0,1 mm.
10. Hemasitometer sangat direkomendasikan untuk menghitung bakteri.
11. Pada praktikum, 1 mL dari tiap LP dimasukkan ke masing-masing tiga tabung LSTB.

<details>
<summary><b>🔑 Kunci B/S</b></summary>

| No | B/S | Koreksi |
|---|---|---|
| 1 | S | Untuk jumlah **sedikit** (tetap pakai pengenceran) |
| 2 | B | |
| 3 | B | |
| 4 | S | **Tidak dapat** → hitungan total sel |
| 5 | B | |
| 6 | S | Kanan & bawah **tidak** dihitung |
| 7 | B | |
| 8 | S | **Perkiraan** (*most probable*) |
| 9 | B | |
| 10 | S | **Tidak direkomendasikan** untuk bakteri |
| 11 | B | |
</details>
