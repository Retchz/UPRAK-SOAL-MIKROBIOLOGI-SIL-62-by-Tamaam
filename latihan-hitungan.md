# 🧮 Hitungan — Rumus, Jebakan & 50 Latihan

[← README](../README.md)

> Ujian **tanpa kalkulator** → semua soal di sini bisa dikerjakan manual. Tulis **rumus → substitusi → hasil + satuan**. Semua angka kunci di file ini sudah dicek ulang dengan perhitungan komputer.

## 0. Tujuh jebakan yang paling sering bikin salah

| # | Jebakan | Yang benar |
|---|---|---|
| 1 | Pengenceran 10⁻⁵ lalu dikali 10⁻⁵ | Hasil = koloni × **10⁵** (kebalikan pengenceran) |
| 2 | Volume tanam dihitung dua kali | Kalau faktor sudah "1 : 2.000.000" (sudah termasuk 0,5 mL), **jangan** bagi 0,5 lagi. Lihat [catatan slide](../CATATAN-SLIDE-KELIRU.md) |
| 3 | Merata-ratakan semua cawan | Hanya cawan **30–300** yang dirata-rata; TBUD/TSUD dibuang |
| 4 | Lupa konversi mm³ → mL | **1 mL = 1.000 mm³** → sel/mm³ × 1.000 |
| 5 | Lupa faktor pengenceran hemasitometer | Kalikan dengan pengenceran (10× atau 100×) |
| 6 | MPN: salah pilih tabung | Pakai **pengenceran tabung tengah** dari 3 seri |
| 7 | OD terkoreksi dikurangi akuades | Dikurangi **blanko (media steril)**; akuades hanya untuk nol-kan alat |

**Trik notasi ilmiah:** 170 = 1,7 × 10²; 1 : 200.000 = 2 × 10⁵. Kalikan angka depan, **jumlahkan pangkat**. Bagi 0,1 = ×10; bagi 0,5 = ×2; bagi 0,2 = ×5.

---

## 1. Menimbang bubuk medium

**Rumus:** massa (g) = (g per 1000 mL tertera di botol ÷ 1000) × volume (mL)

| No | Soal |
|---|---|
| 1.1 | Komposisi NA 20 g/L. Berapa gram bubuk untuk **480 mL** larutan medium? |
| 1.2 | Butuh NA untuk 8 cawan @12 mL dan 1 tabung agar miring 4 mL. Berapa mL medium dan berapa gram NA (20 g/L)? |
| 1.3 | TSA 40 g/L untuk 15 cawan @15 mL dan 6 tabung @5 mL. Berapa gram? |
| 1.4 | PDA 39 g/L untuk 250 mL. Berapa gram? |
| 1.5 | NB 8 g/L untuk 350 mL. Berapa gram NB? Jika ingin dibuat semi padat (0,75% agar) dan padat (1,5% agar), berapa gram agar yang ditambahkan? |
| 1.6 | Kamu sudah menimbang 3 g NA (20 g/L). Berapa mL medium yang jadi, dan cukup untuk berapa cawan @15 mL? |
| 1.7 | NA dibuat dari komponen per liter: ekstrak daging 3 g, pepton 5 g, agar 15 g. Berapa gram tiap komponen untuk 300 mL? |

<details>
<summary><b>🔑 Pembahasan</b></summary>

- **1.1** 20/1000 × 480 = **9,6 g**
- **1.2** 12 × 8 = 96 mL + 4 mL = **100 mL** → 20/1000 × 100 = **2 g**
- **1.3** 15 × 15 = 225 + 6 × 5 = 30 → 255 mL → 40/1000 × 255 = **10,2 g**
- **1.4** 39/1000 × 250 = **9,75 g**
- **1.5** NB: 8/1000 × 350 = **2,8 g**. Agar 0,75% = 0,75 g/100 mL → 0,0075 × 350 = **2,625 g**; agar 1,5% → 0,015 × 350 = **5,25 g** (ditambahkan **sebelum** sterilisasi)
- **1.6** 3 ÷ (20/1000) = **150 mL** → 150 / 15 = **10 cawan**
- **1.7** × 0,3 → ekstrak daging **0,9 g**, pepton **1,5 g**, agar **4,5 g**
</details>

---

## 2. Pengenceran serial — volume sampel (X) & pengencer (Y)

**Rumus:** pengenceran = X / (X + Y) → **X = volume total × pengenceran**, **Y = volume total − X**.
Pengenceran bertingkat → **dikalikan**: 10⁻¹ × 10⁻² = 10⁻³.
Faktor cawan = pengenceran tabung × volume tanam (mL).

| No | Soal |
|---|---|
| 2.1 | Buat 10 mL pengenceran 10⁻¹. X dan Y (NaCl 0,85%)? |
| 2.2 | Buat 10 mL pengenceran 1 : 100. X dan Y? |
| 2.3 | Buat 5 mL pengenceran 1 : 50. X dan Y? |
| 2.4 | Buat 10 mL pengenceran 1 : 20. X dan Y? |
| 2.5 | Dari tabung 10⁻², buat 10 mL tabung 10⁻⁴. X dan Y? |
| 2.6 | Sampel → 1 mL ke 9 mL → 1 mL ke 9 mL → 1 mL ke 9 mL. Pengenceran tabung terakhir? |
| 2.7 | Sampel → 1 mL + 9 mL → 0,1 mL + 9,9 mL → 1 mL + 9 mL. Dari tabung terakhir ditanam 0,1 mL dan tumbuh 156 koloni. Pengenceran tiap tabung, faktor cawan, dan CFU/mL? |
| 2.8 | Pipet apa yang dipakai untuk X dan Y pada soal 2.1? |
| 2.9 | (Skema slide) Berapa faktor pengenceran cawan bila ditanam 0,5 mL dari tabung 10⁻⁵? Bila 0,1 mL dari tabung 10⁻⁶? |
| 2.10 | Suspensi 10⁸ sel/mL ingin dibuat 10 mL suspensi 10⁶ sel/mL. Volume suspensi awal dan pengencer? |

<details>
<summary><b>🔑 Pembahasan</b></summary>

- **2.1** X = 10 × 10⁻¹ = **1 mL**; Y = **9 mL**
- **2.2** X = 10 × 1/100 = **0,1 mL**; Y = **9,9 mL**
- **2.3** X = 5 × 1/50 = **0,1 mL**; Y = **4,9 mL**
- **2.4** X = 10 × 1/20 = **0,5 mL**; Y = **9,5 mL**
- **2.5** Perlu pengenceran tambahan 10⁻² → X = 10 × 10⁻² = **0,1 mL** dari tabung 10⁻²; Y = **9,9 mL**
- **2.6** 10⁻¹ × 10⁻¹ × 10⁻¹ = **10⁻³**
- **2.7** Tabung: 10⁻¹ → 10⁻¹ × 10⁻² = 10⁻³ → 10⁻³ × 10⁻¹ = **10⁻⁴**. Faktor cawan = 10⁻⁴ × 0,1 = **10⁻⁵**. CFU/mL = 156 × 10⁵ = **1,56 × 10⁷ CFU/mL**
- **2.8** X 1 mL → **pipet 1 mL**; Y 9 mL → **pipet 10 mL**
- **2.9** 10⁻⁵ × 0,5 = 5 × 10⁻⁶ → **1 : 200.000 (2 × 10⁵)**; 10⁻⁶ × 0,1 = 10⁻⁷ → **1 : 10.000.000 (10⁷)**
- **2.10** C₁V₁ = C₂V₂ → 10⁸ × V₁ = 10⁶ × 10 → V₁ = **0,1 mL**; pengencer **9,9 mL**
</details>

---

## 3. Hitungan cawan (TPC)

**Rumus:**

$$\text{CFU/mL} = \text{jumlah koloni} \times \frac{1}{\text{pengenceran tabung}} \times \frac{1}{\text{volume tanam (mL)}}$$

> Versi teks: **CFU/mL = koloni × (1 / pengenceran tabung) × (1 / volume tanam)**

atau, jika yang diberikan **faktor pengenceran cawan** (sudah termasuk volume): **CFU/mL = jumlah koloni × faktor**.
Langkah: **(1)** coret cawan TBUD (>300) & TSUD (<30) → **(2)** hitung tiap cawan valid → **(3)** rata-ratakan → **(4)** tulis notasi ilmiah, 2 desimal.

| No | Soal |
|---|---|
| 3.1 | (Data slide) 1 : 200.000 → 320 koloni; 1 : 1.000.000 → 170; 1 : 2.000.000 → 80; 1 : 10.000.000 → 37. Hitung CFU/mL. |
| 3.2 | Tabung 10⁻⁵, ditanam 0,1 mL, tumbuh 245 koloni. CFU/mL? |
| 3.3 | Tabung 10⁻⁶, ditanam 0,5 mL, tumbuh 105 koloni. CFU/mL? Mengapa jawaban "105/0,5 × 2×10⁶ = 4,2 × 10⁸" keliru? |
| 3.4 | Cawan tuang 1 mL: 10⁻⁴ = 450 koloni, 10⁻⁵ = 62, 10⁻⁶ = 8. CFU/mL? |
| 3.5 | Duplo dari tabung 10⁻⁵ (0,1 mL): 230 dan 250 koloni. CFU/mL dan log-nya? |
| 3.6 | Suspensi berisi 3 × 10⁸ CFU/mL. Jika ditanam 0,1 mL dari tabung 10⁻⁵ dan 10⁻⁶, berapa koloni yang diharapkan? Mana yang valid? |
| 3.7 | Cawan dengan faktor 1 : 10⁷ berisi 25 koloni. Bagaimana dilaporkan? |
| 3.8 | Mengapa satuannya CFU, bukan "sel"? |

<details>
<summary><b>🔑 Pembahasan</b></summary>

- **3.1** 320 → **TBUD**, dibuang. 170 × 10⁶ = 1,7 × 10⁸; 80 × 2 × 10⁶ = 1,6 × 10⁸; 37 × 10⁷ = 3,7 × 10⁸. Rata-rata = (1,7 + 1,6 + 3,7)/3 × 10⁸ = 7,0/3 × 10⁸ = **2,33 × 10⁸ ≈ 2,3 × 10⁸ CFU/mL**
- **3.2** 245 × 10⁵ / 0,1 = 245 × 10⁶ = **2,45 × 10⁸ CFU/mL**
- **3.3** 105 × 10⁶ / 0,5 = **2,1 × 10⁸ CFU/mL**. "2 × 10⁶" itu **sudah** = 10⁶ × (1/0,5); kalau masih dibagi 0,5 lagi, volume dihitung dua kali → hasil jadi 2× terlalu besar (4,2 × 10⁸)
- **3.4** 450 TBUD, 8 TSUD → hanya 62 × 10⁵ / 1 = **6,2 × 10⁶ CFU/mL**
- **3.5** Rata-rata 240 → 240 × 10⁵ / 0,1 = **2,4 × 10⁸ CFU/mL**; log₁₀ = log 2,4 + 8 = 0,38 + 8 = **8,38**
- **3.6** 10⁻⁵: 3 × 10⁸ × 10⁻⁵ × 0,1 = **300 koloni** (batas atas, masih valid); 10⁻⁶: **30 koloni** (batas bawah, masih valid)
- **3.7** < 30 → **TSUD**, tidak dimasukkan dalam perhitungan
- **3.8** Satu koloni bisa berasal dari **satu sel atau sekelompok sel** (*colony forming unit*), jadi CFU bukan jumlah sel sebenarnya
</details>

---

## 4. Turbidimetri

**Rumus:** OD terkoreksi = OD sampel − OD blanko · OD akhir = rata-rata ulangan · Koloni tiap pengenceran = TPC rata-rata ÷ faktor pengenceran · log sel = log₁₀(CFU/mL) · *(literatur)* A = −log T = 2 − log %T

| No | Soal |
|---|---|
| 4.1 | Abs sampel 1,290; abs blanko 0,042. Absorbansi terkoreksi? |
| 4.2 | Ulangan 1: OD 1,218 (blanko 0,096); ulangan 2: OD 1,248 (blanko 0,099). OD terkoreksi tiap ulangan dan OD akhir? |
| 4.3 | Rata-rata TPC 6,25 × 10⁸ CFU/mL. Jumlah koloni pada pengenceran absorbansi 1 : 2 dan log selnya? |
| 4.4 | Rata-rata TPC 2,3 × 10⁸. Hitung koloni & log sel untuk 1:1, 1:2, 1:4, 1:8, 1:16. |
| 4.5 | Jika A = 0,5, berapa %T? Jika %T = 25%, berapa A? Jika alat dinolkan dengan akuades, A dan %T-nya? |
| 4.6 | Kurva standar slide: y = 30,87x − 16,109 dengan y = jumlah koloni (×10⁷) dan x = OD. Perkirakan jumlah sel jika OD = 0,90. Apa kelemahan persamaan ini? |

<details>
<summary><b>🔑 Pembahasan</b></summary>

- **4.1** 1,290 − 0,042 = **1,248**
- **4.2** 1,218 − 0,096 = **1,122**; 1,248 − 0,099 = **1,149**; OD akhir = (1,122 + 1,149)/2 = **1,136** (di slide tertulis 1,121 & 1,151 — salah ketik, rata-rata tetap 1,136)
- **4.3** 6,25 × 10⁸ / 2 = **3,125 × 10⁸ ≈ 3,12 × 10⁸ CFU/mL**; log = **8,49**
- **4.4** 1:1 → 2,3 × 10⁸ (log **8,36**) · 1:2 → 1,15 × 10⁸ (**8,06**) · 1:4 → 5,75 × 10⁷ (**7,76**) · 1:8 → 2,88 × 10⁷ (**7,46**) · 1:16 → 1,44 × 10⁷ (**7,16**). (Tiap pengenceran 2× → log turun 0,30)
- **4.5** %T = 100 × 10⁻⁰·⁵ = **31,6%**; A = −log 0,25 = **0,60**; alat dinolkan: **A = 0, %T = 100%**
- **4.6** y = 30,87 × 0,90 − 16,109 = 27,78 − 16,11 = **11,67 → 1,17 × 10⁸ sel/mL**. Kelemahan: R² persamaan ini hanya **0,875** (< 0,98) → tidak linear; dengan sumbu X = log sel, R² = 0,991. Persamaan juga hanya berlaku untuk spesies, medium, dan kondisi kultur yang sama
</details>

---

## 5. MPN

**Rumus (slide):**

$$\text{MPN/mL} = \frac{\text{nilai MPN tabel} \times \dfrac{1}{\text{pengenceran tabung tengah}}}{100}$$

> Versi teks: **MPN/mL = [nilai tabel × (1 / pengenceran tabung tengah)] ÷ 100**

Untuk seri 10⁻¹, 10⁻², 10⁻³ (tengah 10⁻²) → hasil **= nilai tabel**. Geser satu tingkat lebih encer → ×10.

**Tabel MPN 3 tabung (FDA BAM Appendix 2, Tabel 1; inokulum 0,1 / 0,01 / 0,001):**

| Kombinasi | MPN | Kombinasi | MPN | Kombinasi | MPN | Kombinasi | MPN |
|---|---|---|---|---|---|---|---|
| 0-0-0 | <3,0 | 1-2-0 | 11 | 2-2-0 | 21 | 3-1-0 | 43 |
| 0-0-1 | 3,0 | 1-2-1 | 15 | 2-2-1 | 28 | 3-1-1 | 75 |
| 0-1-0 | 3,0 | 1-3-0 | 16 | 2-2-2 | 35 | 3-1-2 | 120 |
| 0-1-1 | 6,1 | 2-0-0 | 9,2 | 2-3-0 | 29 | 3-1-3 | 160 |
| 0-2-0 | 6,2 | 2-0-1 | 14 | 2-3-1 | 36 | 3-2-0 | 93 |
| 0-3-0 | 9,4 | 2-0-2 | 20 | 3-0-0 | 23 | 3-2-1 | **150** |
| 1-0-0 | 3,6 | 2-1-0 | 15 | 3-0-1 | 38 | 3-2-2 | 210 |
| 1-0-1 | 7,2 | 2-1-1 | 20 | 3-0-2 | 64 | 3-2-3 | 290 |
| 1-0-2 | 11 | 2-1-2 | 27 | 3-3-0 | 240 | 3-3-2 | 1100 |
| 1-1-0 | 7,4 | | | 3-3-1 | 460 | 3-3-3 | >1100 |
| 1-1-1 | 11 | | | | | | |

> Saat ujian tabel biasanya diberikan. Yang dinilai: **membaca kombinasi dengan benar** dan **memakai rumus**.

| No | Soal |
|---|---|
| 5.1 | Kombinasi 3-2-1, pengenceran 10⁻¹, 10⁻², 10⁻³. MPN/mL? |
| 5.2 | Kombinasi 3-1-0, pengenceran sama. MPN/mL? |
| 5.3 | Kombinasi 2-1-0, pengenceran sama. MPN/mL? |
| 5.4 | Kombinasi 3-3-1, pengenceran 10⁻², 10⁻³, 10⁻⁴. MPN/mL? |
| 5.5 | Kombinasi 3-2-0 (pengenceran 10⁻¹–10⁻³). Nyatakan dalam MPN/mL dan MPN/100 mL. |
| 5.6 | Hasil tabung: LS1 +, LS2 +, LS3 +, LS4 +, LS5 −, LS6 +, LS7 −, LS8 −, LS9 + (LS1–3 dari LP1, LS4–6 dari LP2, LS7–9 dari LP3). Tentukan kombinasi dan MPN/mL. |
| 5.7 | Tabung LSTB keruh tetapi tidak ada gas di tabung Durham. Positif atau negatif? |
| 5.8 | Semua tabung negatif (0-0-0). Bagaimana melaporkannya? |

<details>
<summary><b>🔑 Pembahasan</b></summary>

- **5.1** 150 × (1/10⁻²)/100 = 150 × 100/100 = **150 MPN/mL (1,5 × 10²)**
- **5.2** **43 MPN/mL**
- **5.3** **15 MPN/mL**
- **5.4** Tengah = 10⁻³ → 460 × 1.000/100 = **4.600 = 4,6 × 10³ MPN/mL**
- **5.5** **93 MPN/mL** = 93 × 100 = **9,3 × 10³ MPN/100 mL**
- **5.6** LP1: 3 positif; LP2: LS4 + LS6 = 2; LP3: LS9 = 1 → **3-2-1** → **150 MPN/mL**
- **5.7** **Negatif** untuk uji penduga — positif harus **keruh DAN ada gas**
- **5.8** **< 3,0 MPN/mL** (bukan "0")
</details>

---

## 6. Hemasitometer

**Rumus langkah demi langkah (slide):**
1. Total luasan = 0,0025 mm² × jumlah kotak kecil dihitung (80 kotak kecil = **0,2 mm²**)
2. Sel/mm² = total sel ÷ total luasan
3. Sel/mm³ = sel/mm² ÷ kedalaman (**0,1 mm**)
4. Sel/mL = sel/mm³ × **1.000** × faktor pengenceran

**Rumus cepat:** sel/mL = (total sel ÷ jumlah kotak kecil) × **4 × 10⁶** × pengenceran = (total sel ÷ jumlah kotak sedang) × **2,5 × 10⁵** × pengenceran = (total sel ÷ jumlah kotak besar) × **10⁴** × pengenceran.

| No | Soal |
|---|---|
| 6.1 | (Slide) 5 kotak sedang berisi 49, 116, 60, 96, 45 sel. Konsentrasi sel/mL? |
| 6.2 | Suspensi khamir diencerkan 10×. 5 kotak sedang total 210 sel. Sel/mL suspensi awal? |
| 6.3 | 4 kotak besar (sudut) total 120 sel, tanpa pengenceran. Sel/mL? |
| 6.4 | Seluruh 25 kotak sedang (kotak tengah 1 mm²) total 520 sel. Sel/mL? |
| 6.5 | Diencerkan 100×, 5 kotak sedang total 150 sel. Sel/mL? |
| 6.6 | Hitung volume di atas 1 kotak kecil, 1 kotak sedang, 1 kotak besar (dalam mL). |
| 6.7 | Satu kotak: 12 sel di dalam, 3 menyentuh garis atas, 2 menyentuh garis kiri, 4 menyentuh garis kanan, 1 menyentuh garis bawah. Berapa sel yang dihitung? |

<details>
<summary><b>🔑 Pembahasan</b></summary>

- **6.1** Total 366 → 366/0,2 = 1.830 sel/mm² → /0,1 = 18.300 sel/mm³ → ×1.000 = **1,83 × 10⁷ sel/mL** (cek cepat: 366/80 × 4 × 10⁶ = 1,83 × 10⁷ ✔)
- **6.2** 210/0,2 = 1.050 → /0,1 = 10.500 → ×1.000 = 1,05 × 10⁷ → ×10 = **1,05 × 10⁸ sel/mL**
- **6.3** Luas 4 mm² → 120/4 = 30 sel/mm² → /0,1 = 300 sel/mm³ → **3 × 10⁵ sel/mL**
- **6.4** Luas 1 mm² → 520 /0,1 = 5.200 sel/mm³ → **5,2 × 10⁶ sel/mL**
- **6.5** 150/0,2 = 750 → /0,1 = 7.500 → ×1.000 = 7,5 × 10⁶ → ×100 = **7,5 × 10⁸ sel/mL**
- **6.6** Kecil: 0,0025 × 0,1 = 0,00025 mm³ = **2,5 × 10⁻⁷ mL**; sedang: 0,04 × 0,1 = 0,004 mm³ = **4 × 10⁻⁶ mL**; besar: 1 × 0,1 = 0,1 mm³ = **10⁻⁴ mL**
- **6.7** Dihitung: dalam + atas + kiri = 12 + 3 + 2 = **17 sel** (kanan & bawah tidak)
</details>

---

## 7. Lain-lain

| No | Soal |
|---|---|
| 7.1 | Okuler 10×, objektif 40×: perbesaran total? Okuler 15×, objektif 100×? |
| 7.2 | Pipet "10 mL in 1/10": ada berapa garis pendek di antara dua garis panjang berurutan? |
| 7.3 | *(literatur)* Bakteri tumbuh dari 10³ menjadi 10⁶ sel/mL dalam 5 jam. Jumlah generasi (n) dan waktu generasi (g)? (n = (log N − log N₀)/log 2; log 2 = 0,301) |
| 7.4 | *(literatur)* 1 sel dengan waktu generasi 20 menit, berapa sel setelah 2 jam? 5 × 10² sel, g = 30 menit, setelah 3 jam? |
| 7.5 | Diameter zona bening 18 mm, diameter cakram 6 mm. Berapa lebar zona hambat bersih? |

<details>
<summary><b>🔑 Pembahasan</b></summary>

- **7.1** 10 × 40 = **400×**; 15 × 100 = **1500×**
- **7.2** 10 selang @0,1 mL → **9 garis pendek**
- **7.3** n = (6 − 3)/0,301 = **9,97 ≈ 10 generasi**; g = 300 menit / 9,97 = **≈ 30 menit**
- **7.4** 120/20 = 6 generasi → 2⁶ = **64 sel**; 180/30 = 6 generasi → 5 × 10² × 64 = **3,2 × 10⁴ sel**
- **7.5** Jika zona diukur termasuk cakram: **18 mm**; jika diminta zona bersih: 18 − 6 = **12 mm**. Ikuti instruksi soal
</details>
