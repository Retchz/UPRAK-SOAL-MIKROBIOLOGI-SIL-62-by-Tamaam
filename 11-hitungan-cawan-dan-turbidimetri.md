# Bab 11 — Kuantifikasi Bakteri: Hitungan Cawan (TPC) & Pengukuran Massa Sel (Turbidimetri)

[← Bab 10](10-biakan-anaerob-dan-antibiotik.md) · [README](../README.md) · [Bab 12 →](12-mpn-dan-hemasitometer.md)

> Semua latihan angka ada di [`hitungan/latihan-hitungan.md`](../hitungan/latihan-hitungan.md). Di sini fokus konsep.

## Ringkasan

**Tujuan praktikum:** (1) pengenceran serial dan menetapkan konsentrasi suspensi bakteri dengan **hitungan cawan**; (2) menghitung sel dengan **turbidimetri (kolorimetri)**; (3) menentukan **korelasi kekeruhan biakan dengan hitungan sel**.

### Pengenceran serial (biakan *E. coli*, pengencer **NaCl 0,85%**)
- Transfer **0,1 mL → 9,9 mL** = **1 : 100 = 10⁻²**; transfer **1,0 mL → 9,0 mL** = **1 : 10 = 10⁻¹** (volume akhir 10 mL).
- Skema slide: biakan (1:1) → 0,1 mL ke 9,9 mL (**10⁻²**) → 0,1 mL ke 9,9 mL (**10⁻⁴**) → 1 mL ke 9 mL (**10⁻⁵**) → 0,1 mL ke 9,9 mL (**10⁻⁶**, dari 10⁻⁴).
- Ditanam ke **Nutrient agar**: dari 10⁻⁵: **0,5 mL → 1 : 200.000 (2×10⁵)**, **0,1 mL → 1 : 1.000.000 (10⁶)**; dari 10⁻⁶: **0,5 mL → 1 : 2.000.000 (2×10⁶)**, **0,1 mL → 1 : 10.000.000 (10⁷)**.

### Metode hitungan cawan (*Total Plate Count*)
| | **Cawan sebar** (*spread plate*) | **Cawan tuang** (*pour plate*) |
|---|---|---|
| Langkah | Inokulum **dipipet & diteteskan di permukaan** media padat → **disebar merata dengan batang penyebar** → inkubasi 24–48 jam → hitung | Inokulum **dipipet ke cawan petri steril kosong** → **media steril (cair, hangat) dituang** ke cawan yang sama (digoyang agar rata) → memadat → inkubasi 24–48 jam → hitung |
| Letak koloni | **Permukaan** saja | **Permukaan dan di dalam** agar |
| Volume | Kecil (0,1–0,5 mL) agar cepat terserap | Bisa lebih besar (0,1–1 mL) |
| Catatan *(literatur)* | Cocok untuk aerob; koloni mudah diambil | Sel peka panas bisa mati; koloni di dalam agar lebih kecil |

- **Rentang koloni yang dihitung: 30–300.** **> 300 = TBUD** (Terlalu Banyak Untuk Dihitung); **< 30 = TSUD** (Terlalu Sedikit Untuk Dihitung).
- **Rumus:** **CFU/mL = jumlah koloni × faktor pengenceran** (faktor yang sudah termasuk volume tanam) = **jumlah koloni × 1/(pengenceran tabung) × 1/(volume tanam, mL)**.
- **Contoh slide:** 320 koloni (1:200.000) → TBUD, tidak dihitung; 170 (10⁶) → 1,7×10⁸; 80 (2×10⁶) → 1,6×10⁸; 37 (10⁷) → 3,7×10⁸; **rata-rata = 2,3 × 10⁸ CFU/mL** (hasil cawan sebar dan tuang di slide sama).
- **CFU** (*colony forming unit*): satu koloni dianggap berasal dari satu sel **atau sekelompok sel** → TPC hanya menghitung sel **hidup** yang mampu tumbuh *(literatur)*.

### Turbidimetri (pengukuran massa sel)
- Prinsip: makin banyak sel → suspensi makin **keruh** → **absorbansi (OD) naik**.
- Alat: **spektrofotometer Spectronic 20D**, panjang gelombang **620 nm**.
- **Absorbansi** = jumlah cahaya yang **diserap** (tidak menembus) sampel. **Transmitan** = jumlah cahaya yang **diteruskan** (lolos). *(literatur: A = −log T = 2 − log %T)*
- Larutan di kuvet:
  - **Peng-nol: akuades steril** → disetel **A = 0 atau %T = 100%**
  - **Blanko (pengoreksi): media steril (NB)**
  - **Sampel: kultur *E. coli* dalam NB**
- **Pembacaan OD setiap kultur harus < 1**; jika > 1, **encerkan lagi**.
- Pengenceran kultur (**3 mL** dipindahkan berantai ke NB): **1:1, 1:2, 1:4, 1:8, 1:16** + blanko — dari biakan yang sama dengan cawan sebar/tuang.
- **OD terkoreksi = OD sampel − OD blanko.** **OD akhir = rata-rata ulangan.**
- **Jumlah koloni tiap pengenceran = rata-rata TPC ÷ faktor pengenceran** (contoh: 6,25×10⁸ / 2 = 3,12×10⁸). **Log sel = log₁₀(CFU/mL)** (contoh: log 3,12×10⁸ = 8,49).
- **Kurva standar:** **sumbu X = log sel, sumbu Y = absorbansi terkoreksi**, diurutkan dari rendah ke tinggi, tampilkan regresi linear. **R² sebaiknya > 0,98** (kurva linear, menghindari salah estimasi).
- **Syarat memakai persamaan kurva standar:** **spesies bakteri sama, medium sama, kondisi kultur sama.**
- Data diubah (×10⁷, diurutkan) karena data mentah angkanya terlalu besar → diseragamkan satuannya → mudah dipetakan dan diregresi.
- Kelemahan turbidimetri *(literatur)*: **tidak membedakan sel hidup dan mati**, butuh kepadatan sel cukup tinggi, terganggu partikel/warna media.

**Bagian Spectronic 20D (slide):** 1) kompartemen kuvet, 2) layar pembacaan, 3) indikator program (absorbansi/transmitan), 4) tombol program (UV/cahaya tampak), 5–6) pengendali faktor konsentrasi, 7) tombol cetak, 8) **pengatur panjang gelombang**, 9) tombol absorban/transmitan, 10) switch ON/OFF, 11) panel pengatur filter.
**Prinsip kerja:** sumber cahaya → **kolimator (lensa)** → **monokromator (prisma/kisi)** → **pemilih panjang gelombang (celah)** → **sampel dalam kuvet** (I₀ → Iₜ) → **detektor (fotosel)** → **layar digital**.

### Kurva pertumbuhan *(literatur — ditanyakan di catatan kating)*
| Fase | Ciri |
|---|---|
| **Lag** (adaptasi) | Sel beradaptasi, sintesis enzim; jumlah sel hampir tetap |
| **Log / eksponensial** | Pembelahan maksimum & konstan; sel paling seragam & aktif (baik untuk pewarnaan Gram) |
| **Stasioner** | Laju tumbuh = laju mati; nutrisi menipis, metabolit menumpuk; **sporulasi** dimulai |
| **Kematian (penurunan)** | Laju kematian > pembelahan; jumlah sel hidup turun |

---

## A. Pilihan Ganda

1. Rentang jumlah koloni yang memenuhi syarat dihitung adalah …
   - A. 1–30  B. 10–100  C. 30–300  D. 300–3000  E. Semua koloni
2. Cawan berisi 412 koloni dilaporkan sebagai …
   - A. TSUD  B. TBUD  C. 4,12 × 10²  D. Valid  E. Diulang
3. Cawan berisi 18 koloni dilaporkan sebagai …
   - A. TSUD  B. TBUD  C. Valid  D. 1,8 × 10¹ CFU/mL  E. Kontaminasi
4. Pada metode cawan tuang, langkah yang benar adalah …
   - A. Media dituang dulu, memadat, lalu inokulum disebar  B. Inokulum dipipet ke cawan kosong, lalu media cair dituang  C. Inokulum digores kuadran  D. Inokulum ditetes di kertas  E. Inokulum dimasukkan ke tabung Durham
5. Alat untuk meratakan inokulum pada cawan sebar adalah …
   - A. Jarum ose  B. Batang penyebar  C. Pipet tetes  D. Pinset  E. Tusuk gigi
6. Larutan pengencer pada pengenceran serial adalah …
   - A. Akuades  B. Alkohol 70%  C. NaCl 0,85%  D. NB  E. H₂O₂
7. Transfer 0,1 mL ke 9,9 mL pengencer menghasilkan pengenceran …
   - A. 10⁻¹  B. 10⁻²  C. 10⁻³  D. 1:99  E. 1:9,9
8. Larutan yang dipakai untuk men-nol-kan spektrofotometer adalah …
   - A. Kultur *E. coli*  B. Media NB steril  C. Akuades steril  D. NaCl 0,85%  E. Alkohol
9. Blanko (larutan pengoreksi) pada turbidimetri adalah …
   - A. Akuades  B. Media steril (NB)  C. Kultur  D. Kuvet kosong  E. Udara
10. Absorbansi menyatakan …
    - A. Cahaya yang diteruskan  B. Cahaya yang diserap sampel  C. Panjang gelombang  D. Jumlah koloni  E. Kedalaman kuvet
11. Jika OD kultur > 1, yang harus dilakukan adalah …
    - A. Langsung dicatat  B. Diencerkan lagi  C. Dipanaskan  D. Ditambah blanko  E. Diganti kuvet
12. Panjang gelombang yang dipakai pada pengukuran OD praktikum adalah …
    - A. 260 nm  B. 420 nm  C. 540 nm  D. 620 nm  E. 750 nm
13. Nilai R² kurva standar sebaiknya …
    - A. < 0,5  B. 0,8  C. > 0,98  D. = 0  E. Negatif
14. Syarat memakai persamaan kurva standar untuk menduga jumlah sel adalah, **kecuali** …
    - A. Spesies sama  B. Medium sama  C. Kondisi kultur sama  D. Panjang gelombang sama  E. Warna tutup kuvet sama
15. Kelemahan turbidimetri adalah …
    - A. Butuh 48 jam  B. Tidak membedakan sel hidup dan mati  C. Hanya untuk khamir  D. Membutuhkan cawan  E. Tidak memakai alat
16. Fase pertumbuhan dengan laju pembelahan maksimum disebut fase …
    - A. Lag  B. Log (eksponensial)  C. Stasioner  D. Kematian  E. Adaptasi
17. Komponen spektrofotometer yang memisahkan cahaya menjadi panjang gelombang tertentu adalah …
    - A. Kuvet  B. Detektor  C. Monokromator (prisma/kisi)  D. Layar  E. Kolimator
18. Pada kurva standar format laporan, sumbu X dan Y berturut-turut adalah …
    - A. Absorbansi; log sel  B. Log sel; absorbansi terkoreksi  C. Waktu; OD  D. Koloni; pengenceran  E. Transmitan; waktu

<details>
<summary><b>🔑 Kunci PG</b></summary>

| No | Jawaban | No | Jawaban |
|---|---|---|---|
| 1 | C | 10 | B |
| 2 | B | 11 | B |
| 3 | A | 12 | D |
| 4 | B | 13 | C |
| 5 | B | 14 | E |
| 6 | C | 15 | B |
| 7 | B | 16 | B |
| 8 | C | 17 | C |
| 9 | B | 18 | B |
</details>

## B. Isian Singkat

1. Singkatan TBUD: ……; TSUD: ……
2. Dua metode hitungan cawan: …… dan ……
3. Satuan hasil hitungan cawan: ……
4. Rumus OD terkoreksi: ……
5. Nama spektrofotometer di praktikum: ……
6. Absorbansi saat peng-nol: ……; transmitan: ……
7. Turbidimetri disebut juga pengukuran ……
8. Volume yang dipindahkan pada pengenceran kultur untuk turbidimetri: …… mL.
9. Pengenceran kultur untuk turbidimetri: ……
10. Komponen spektrofotometer yang menangkap cahaya yang diteruskan: ……
11. Empat fase kurva pertumbuhan: ……
12. Kenapa data koloni diubah ke log sel sebelum kurva standar? ……
13. Rata-rata TPC 2,3 × 10⁸ CFU/mL; jumlah sel pada pengenceran 1:4 = ……
14. Faktor pengenceran cawan untuk 0,5 mL dari tabung 10⁻⁵: ……

<details>
<summary><b>🔑 Kunci Isian</b></summary>

1. Terlalu Banyak Untuk Dihitung; Terlalu Sedikit Untuk Dihitung
2. Cawan sebar (*spread*); cawan tuang (*pour*)
3. CFU/mL (koloni/mL)
4. OD sampel − OD blanko
5. Spectronic 20D
6. 0; 100%
7. Massa sel
8. 3 mL
9. 1:1, 1:2, 1:4, 1:8, 1:16
10. Detektor (fotosel)
11. Lag, log (eksponensial), stasioner, kematian
12. Angka mentah terlalu besar & hubungan OD–jumlah sel tidak linear pada skala biasa; dengan log hubungan lebih linear (R² tinggi) dan mudah diregresi
13. 2,3 × 10⁸ / 4 = 5,75 × 10⁷ (≈ 5,8 × 10⁷) CFU/mL
14. 10⁻⁵ × 0,5 = 5 × 10⁻⁶ → 1 : 200.000 (2 × 10⁵)
</details>

## C. Benar / Salah

1. Cawan dengan 300 koloni masih memenuhi syarat dihitung.
2. Pada cawan sebar, koloni tumbuh di dalam agar.
3. Turbidimetri dapat membedakan sel hidup dan mati.
4. Spektrofotometer disetel nol menggunakan akuades steril.
5. OD terkoreksi diperoleh dengan mengurangkan OD blanko dari OD sampel.
6. Hitungan cawan hanya menghitung sel yang hidup dan dapat membentuk koloni.
7. Kurva standar dengan R² = 0,875 sudah dianggap linear dan baik.
8. Persamaan kurva standar *E. coli* di NB boleh dipakai untuk *Bacillus* di TSB.
9. Transmitan adalah jumlah cahaya yang diteruskan melewati sampel.
10. Pada fase stasioner, laju pertumbuhan sama dengan laju kematian.

<details>
<summary><b>🔑 Kunci B/S</b></summary>

| No | B/S | Koreksi |
|---|---|---|
| 1 | B | Rentang 30–300 (inklusif) |
| 2 | S | **Permukaan** saja |
| 3 | S | **Tidak** dapat |
| 4 | B | |
| 5 | B | |
| 6 | B | |
| 7 | S | Harus **> 0,98** |
| 8 | S | Spesies, medium, kondisi harus sama |
| 9 | B | |
| 10 | B | |
</details>
