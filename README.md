# 🧬 Praktikum Kecerdasan Buatan — Algoritma Genetika 1

> Implementasi Algoritma Genetika untuk menyelesaikan **Knapsack Problem** menggunakan Python.

---

## 📋 Daftar Isi

- [Deskripsi Proyek](#deskripsi-proyek)
- [Struktur File](#struktur-file)
- [Instalasi & Cara Menjalankan](#instalasi--cara-menjalankan)
- [Penjelasan Teori](#penjelasan-teori)
- [Penjelasan Kode Per File](#penjelasan-kode-per-file)
  - [1. inisiasipopulasi.py](#1-inisiasipopulasipy)
  - [2. EvaluasiFitness.py](#2-evaluasifitnesspy)
  - [3. selection.py](#3-selectionpy)
  - [4. crossover.py](#4-crossoverpy)
  - [5. mutation.py](#5-mutationpy)
  - [6. main.py](#6-mainpy)
- [Alur Kerja Program](#alur-kerja-program)
- [Contoh Output](#contoh-output)
- [Parameter GA](#parameter-ga)

---

## Deskripsi Proyek

Proyek ini merupakan implementasi **Algoritma Genetika (AG)** dari nol menggunakan Python murni. Algoritma Genetika adalah metode optimasi berbasis populasi yang terinspirasi dari proses evolusi biologis (seleksi alam, kawin silang, dan mutasi).

**Studi kasus yang digunakan: Knapsack Problem**

Diberikan sejumlah barang dengan nilai dan bobot tertentu, serta tas dengan kapasitas terbatas. Tujuannya adalah memilih kombinasi barang yang **memaksimalkan total nilai** tanpa melebihi kapasitas tas.

---

## Struktur File

```
AlgoritmaGenetika/
│
├── inisiasipopulasi.py   # Tahap 1: Inisialisasi populasi awal secara acak
├── EvaluasiFitness.py    # Tahap 2: Evaluasi nilai fitness setiap individu
├── selection.py          # Tahap 3: Seleksi individu terbaik sebagai parent
├── crossover.py          # Tahap 4: Kawin silang dua parent untuk menghasilkan anak
├── mutation.py           # Tahap 5: Mutasi anak untuk menjaga keragaman genetik
├── main.py               # File utama: menjalankan seluruh proses GA
└── README.md             # Dokumentasi proyek
```

---

## Instalasi & Cara Menjalankan

### Prasyarat

- Python 3.7 atau lebih baru
- Library `matplotlib`

### Langkah Instalasi

```bash
# 1. Clone atau download semua file ke dalam satu folder
mkdir AlgoritmaGenetika
cd AlgoritmaGenetika

# 2. Install library yang diperlukan
pip install matplotlib

# 3. Jalankan program utama
python main.py
```

### Menjalankan Per Modul (Opsional)

Setiap file dapat dijalankan secara mandiri untuk melihat output masing-masing tahap:

```bash
python inisiasipopulasi.py   # Lihat populasi awal yang dibangkitkan
python EvaluasiFitness.py    # Lihat nilai fitness contoh populasi
python selection.py          # Lihat hasil seleksi parent
python crossover.py          # Lihat hasil crossover dua parent
python mutation.py           # Lihat hasil mutasi kromosom
```

---

## Penjelasan Teori

### Apa itu Algoritma Genetika?

Algoritma Genetika (AG) pertama kali dikembangkan oleh **John Holland** pada tahun 1960-an di University of Michigan. AG adalah metode pencarian solusi optimal yang meniru proses evolusi makhluk hidup.

### Representasi Kromosom

Dalam Knapsack Problem, setiap **individu (kromosom)** direpresentasikan sebagai array biner:

```
Kromosom: [1, 0, 1, 0, 1]
            ↑  ↑  ↑  ↑  ↑
         B1 B2 B3 B4 B5

1 = Barang dipilih (masuk ke tas)
0 = Barang tidak dipilih
```

### Siklus Algoritma Genetika

```
Populasi Awal → Evaluasi Fitness → Seleksi → Crossover → Mutasi → Populasi Baru
                      ↑                                                  |
                      └──────────────────────────────────────────────────┘
                                    (Ulangi N generasi)
```

---

## Penjelasan Kode Per File

---

### 1. `inisiasipopulasi.py`

**Tujuan:** Membangkitkan populasi awal secara acak sebagai titik awal evolusi.

```python
import random

def inisialisasi_populasi(jumlah_populasi, jumlah_gen):
    populasi = []
    for i in range(jumlah_populasi):
        kromosom = [random.randint(0, 1) for _ in range(jumlah_gen)]
        populasi.append(kromosom)
    return populasi
```

**Penjelasan baris per baris:**

| Baris                             | Penjelasan                                                |
| --------------------------------- | --------------------------------------------------------- |
| `populasi = []`                   | Membuat list kosong untuk menampung semua individu        |
| `for i in range(jumlah_populasi)` | Perulangan sebanyak jumlah individu yang diinginkan       |
| `random.randint(0, 1)`            | Menghasilkan angka biner acak (0 atau 1) untuk setiap gen |
| `populasi.append(kromosom)`       | Menambahkan kromosom yang sudah dibuat ke dalam populasi  |

**Contoh output** (10 individu, 5 gen):

```
Populasi Awal:
Individu 1: [1, 1, 0, 0, 1]
Individu 2: [1, 0, 1, 0, 0]
Individu 3: [0, 1, 1, 0, 1]
...
```

---

### 2. `EvaluasiFitness.py`

**Tujuan:** Mengukur seberapa "baik" setiap individu dalam memecahkan masalah. Fitness yang lebih tinggi = solusi yang lebih baik.

```python
def hitung_fitness(kromosom, barang, kapasitas_tas):
    total_harga = 0
    total_bobot = 0
    for i in range(len(kromosom)):
        if kromosom[i] == 1:
            total_harga += barang[i][1]
            total_bobot += barang[i][2]
    if total_bobot > kapasitas_tas:
        return 0  # Penalti: bobot melebihi kapasitas
    else:
        return total_harga
```

**Penjelasan logika:**

1. Iterasi setiap gen dalam kromosom
2. Jika gen bernilai `1`, tambahkan harga dan bobot barang ke total
3. Setelah semua gen diperiksa:
   - Jika `total_bobot > kapasitas_tas` → **fitness = 0** (solusi tidak valid, diberi penalti)
   - Jika tidak → **fitness = total_harga** (semakin tinggi semakin baik)

**Ilustrasi:**

```
Barang:    [B1(60,10), B2(100,20), B3(120,30), B4(90,25), B5(70,15)]
Kromosom:  [0,         1,          0,           1,          0        ]
                       ↑                         ↑
                    dipilih                   dipilih

Total harga = 100 + 90 = 190
Total bobot = 20 + 25  = 45  ✅ (≤ 50, kapasitas tidak terlampaui)
Fitness     = 190
```

---

### 3. `selection.py`

**Tujuan:** Memilih individu terbaik dari populasi untuk menjadi "orang tua" (parent) generasi berikutnya.

File ini mengimplementasikan **dua metode seleksi**:

---

#### A. Roulette Wheel Selection

Setiap individu mendapat "slot" pada roda roulette yang besarnya **proporsional terhadap nilai fitness-nya**. Individu dengan fitness lebih besar → slot lebih besar → peluang terpilih lebih besar.

```python
def roulette_wheel_selection(populasi, fitness_populasi):
    total_fitness = sum(fitness_populasi)
    if total_fitness == 0:
        idx = random.randrange(len(populasi))
        return populasi[idx], idx

    probabilitas = [fitness / total_fitness for fitness in fitness_populasi]

    kumulatif_prob = []
    kumulatif = 0
    for p in probabilitas:
        kumulatif += p
        kumulatif_prob.append(kumulatif)

    r = random.random()
    for i, kum_prob in enumerate(kumulatif_prob):
        if r <= kum_prob:
            return populasi[i], i

    return populasi[-1], len(populasi)-1
```

**Langkah-langkah:**

```
Fitness:           [10,  20,  30,  40]
Total fitness:      100

Probabilitas:      [0.1, 0.2, 0.3, 0.4]
Prob. Kumulatif:   [0.1, 0.3, 0.6, 1.0]

Bilangan acak r = 0.45
→ r > 0.1 (Individu 1 tidak terpilih)
→ r > 0.3 (Individu 2 tidak terpilih)
→ r ≤ 0.6 ✅ → Individu 3 TERPILIH
```

---

#### B. Tournament Selection

Beberapa individu dipilih secara acak, lalu yang terbaik di antara mereka yang menjadi parent.

```python
def tournament_selection(populasi, fitness_populasi, k=3):
    if len(populasi) < k:
        k = len(populasi)
    peserta_indices = random.sample(range(len(populasi)), k)
    peserta = [(populasi[i], fitness_populasi[i], i) for i in peserta_indices]
    peserta.sort(key=lambda x: x[1], reverse=True)
    return peserta[0][0], peserta[0][2]
```

**Langkah-langkah:**

```
Populasi:  [Ind1, Ind2, Ind3, Ind4, Ind5, Ind6]
Fitness:   [ 30,   50,   70,   60,   80,   40 ]

k = 3 → pilih 3 peserta acak: [Ind2, Ind4, Ind6]
Fitness peserta: [50, 60, 40]

Pemenang: Ind4 (fitness = 60, tertinggi di antara peserta)
```

---

### 4. `crossover.py`

**Tujuan:** Menggabungkan dua parent untuk menghasilkan dua individu baru (anak/offspring) yang mewarisi sifat dari kedua orang tuanya.

File ini mengimplementasikan **tiga metode crossover**:

---

#### A. One-Point Crossover

Dipilih satu titik potong secara acak. Gen sebelum titik berasal dari parent1, gen sesudahnya dari parent2.

```python
def one_point_crossover(parent1, parent2):
    titik_potong = random.randint(1, len(parent1)-1)
    anak1 = parent1[:titik_potong] + parent2[titik_potong:]
    anak2 = parent2[:titik_potong] + parent1[titik_potong:]
    return anak1, anak2
```

**Ilustrasi** (titik potong di posisi 2):

```
Parent1: [1, 0 | 1, 1, 0]
Parent2: [0, 1 | 0, 0, 1]
               ↑ titik potong

Anak1:   [1, 0 | 0, 0, 1]   ← bagian depan P1 + bagian belakang P2
Anak2:   [0, 1 | 1, 1, 0]   ← bagian depan P2 + bagian belakang P1
```

---

#### B. Two-Point Crossover

Dipilih dua titik potong. Segmen di antara kedua titik ditukar antara dua parent.

```python
def two_point_crossover(parent1, parent2):
    titik1 = random.randint(1, len(parent1)-2)
    titik2 = random.randint(titik1+1, len(parent1)-1)
    anak1 = parent1[:titik1] + parent2[titik1:titik2] + parent1[titik2:]
    anak2 = parent2[:titik1] + parent1[titik1:titik2] + parent2[titik2:]
    return anak1, anak2
```

**Ilustrasi** (titik di posisi 2 dan 4):

```
Parent1: [1, 0 | 1, 1 | 0]
Parent2: [0, 1 | 0, 0 | 1]
               ↑       ↑

Anak1:   [1, 0 | 0, 0 | 0]   ← depan P1 + tengah P2 + belakang P1
Anak2:   [0, 1 | 1, 1 | 1]   ← depan P2 + tengah P1 + belakang P2
```

---

#### C. Uniform Crossover

Sebuah **mask biner acak** dibuat. Untuk setiap posisi gen, jika mask = 0 ambil dari parent asalnya; jika mask = 1 tukar antar parent.

```python
def uniform_crossover(parent1, parent2):
    mask = [random.randint(0, 1) for _ in range(len(parent1))]
    anak1 = []
    anak2 = []
    for i in range(len(parent1)):
        if mask[i] == 0:
            anak1.append(parent1[i])
            anak2.append(parent2[i])
        else:
            anak1.append(parent2[i])
            anak2.append(parent1[i])
    return anak1, anak2
```

**Ilustrasi:**

```
Mask:    [0, 1, 0, 1, 0]
Parent1: [1, 0, 1, 1, 0]
Parent2: [0, 1, 0, 0, 1]

Posisi 0: mask=0 → Anak1 ambil P1(1), Anak2 ambil P2(0)
Posisi 1: mask=1 → Anak1 ambil P2(1), Anak2 ambil P1(0)  ← TUKAR
Posisi 2: mask=0 → Anak1 ambil P1(1), Anak2 ambil P2(0)
Posisi 3: mask=1 → Anak1 ambil P2(0), Anak2 ambil P1(1)  ← TUKAR
Posisi 4: mask=0 → Anak1 ambil P1(0), Anak2 ambil P2(1)

Anak1: [1, 1, 1, 0, 0]
Anak2: [0, 0, 0, 1, 1]
```

---

### 5. `mutation.py`

**Tujuan:** Melakukan perubahan kecil secara acak pada kromosom anak untuk menjaga **keragaman genetik** populasi dan mencegah algoritma terjebak pada solusi lokal.

File ini mengimplementasikan **tiga metode mutasi**:

---

#### A. Swap Mutation

Menukar posisi dua gen yang dipilih secara acak.

```python
def swap_mutation(kromosom):
    kromosom = list(kromosom)
    posisi1, posisi2 = random.sample(range(len(kromosom)), 2)
    kromosom[posisi1], kromosom[posisi2] = kromosom[posisi2], kromosom[posisi1]
    return kromosom
```

**Ilustrasi** (tukar posisi 1 dan 3):

```
Sebelum: [1, 0, 1, 1, 0]
               ↑     ↑
Sesudah: [1, 1, 1, 0, 0]
```

---

#### B. Inversion Mutation

Membalik urutan gen dalam segmen tertentu.

```python
def inversion_mutation(kromosom):
    posisi1 = random.randint(0, len(kromosom) - 2)
    posisi2 = random.randint(posisi1 + 1, len(kromosom) - 1)
    kromosom[posisi1:posisi2] = list(reversed(kromosom[posisi1:posisi2]))
    return kromosom
```

**Ilustrasi** (segmen posisi 1 sampai 3):

```
Sebelum: [1, 0, 1, 1, 0]
              [0, 1] ← segmen ini dibalik
Sesudah: [1, 1, 0, 1, 0]
```

---

#### C. Uniform Mutation

Setiap gen memiliki peluang tertentu (`mutation_rate`) untuk dibalik nilainya (0→1 atau 1→0).

```python
def uniform_mutation(kromosom, mutation_rate=0.1):
    kromosom = list(kromosom)
    for i in range(len(kromosom)):
        if random.random() < mutation_rate:
            kromosom[i] = 1 - kromosom[i]  # Flip: 0→1 atau 1→0
    return kromosom
```

**Ilustrasi** (mutation_rate = 0.1, gen posisi 2 bermutasi):

```
Sebelum: [0, 1, 1, 0, 1]
                  ↑ gen ini terkena mutasi (1 → 0)
Sesudah: [0, 1, 0, 0, 1]
```

---

### 6. `main.py`

**Tujuan:** Mengintegrasikan semua komponen di atas dan menjalankan proses evolusi selama N generasi.

#### Data Barang

```python
barang = [
    ("Barang1", 60, 10),   # (nama, nilai, bobot)
    ("Barang2", 100, 20),
    ("Barang3", 120, 30),
    ("Barang4", 90, 25),
    ("Barang5", 69, 11),
    ("Barang6", 70, 9),
    ("Barang7", 80, 15),
    ("Barang8", 90, 10),
    ("Barang9", 25, 3)
]
```

#### Fungsi `run_ga()` — Alur Lengkap

```python
def run_ga(jumlah_generasi, jumlah_populasi, prob_crossover, prob_mutasi, kapasitas_tas):
```

**Tahap 1 — Inisialisasi:**

```python
populasi = inisialisasi_populasi(jumlah_populasi, jumlah_gen)
```

Populasi awal sebanyak `jumlah_populasi` individu dibuat secara acak, masing-masing memiliki `jumlah_gen` gen biner.

**Tahap 2 — Loop Generasi:**

```python
for generasi in range(jumlah_generasi):
    fitness_populasi = [hitung_fitness(individu, barang, kapasitas_tas)
                        for individu in populasi]
```

Setiap generasi dimulai dengan menghitung nilai fitness semua individu.

**Tahap 3 — Seleksi Parent:**

```python
parent1, idx1 = roulette_wheel_selection(populasi, fitness_populasi)
parent2, _    = roulette_wheel_selection(available_populasi, available_fitness)
```

Dua parent dipilih menggunakan Roulette Wheel Selection. Parent kedua dipilih dari sisa populasi agar tidak sama dengan parent pertama.

**Tahap 4 — Crossover:**

```python
if random.random() < prob_crossover:
    anak1, anak2 = one_point_crossover(parent1, parent2)
else:
    anak1, anak2 = parent1[:], parent2[:]
```

Dengan probabilitas `prob_crossover`, dua parent menghasilkan dua anak melalui One-Point Crossover. Jika tidak, anak adalah salinan langsung dari parent.

**Tahap 5 — Mutasi:**

```python
if random.random() < prob_mutasi:
    anak1 = swap_mutation(anak1)
if random.random() < prob_mutasi:
    anak2 = swap_mutation(anak2)
```

Setiap anak memiliki peluang `prob_mutasi` untuk mengalami Swap Mutation.

**Tahap 6 — Ganti Populasi:**

```python
new_populasi.extend([anak1, anak2])
populasi = new_populasi[:jumlah_populasi]
```

Populasi lama sepenuhnya digantikan oleh individu-individu baru hasil crossover dan mutasi.

**Tahap 7 — Visualisasi & Hasil:**

Setelah semua generasi selesai, program menampilkan:

- Grafik perkembangan fitness (tertinggi 🔵, rata-rata 🔴, terendah 🟡)
- Barang-barang terpilih dalam solusi terbaik

---

## Alur Kerja Program

```
START
  │
  ▼
[Inisialisasi Populasi]
  Buat N kromosom biner secara acak
  │
  ▼
┌─────────────────────────────────┐
│  LOOP: untuk setiap generasi    │
│                                 │
│  1. Evaluasi Fitness            │
│     Hitung nilai tiap individu  │
│                                 │
│  2. Seleksi                     │
│     Pilih 2 parent terbaik      │
│     (Roulette Wheel)            │
│                                 │
│  3. Crossover                   │
│     Hasilkan 2 anak baru        │
│     (One-Point Crossover)       │
│                                 │
│  4. Mutasi                      │
│     Ubah gen secara acak        │
│     (Swap Mutation)             │
│                                 │
│  5. Ganti Populasi              │
│     Populasi baru = anak-anak   │
└─────────────────────────────────┘
  │
  ▼
[Tampilkan Hasil Terbaik]
  Barang terpilih + total nilai + grafik
  │
  ▼
END
```

---

## Contoh Output

### Output Terminal

```
Nilai Fitness Terbaik: 334
Total Bobot: 48
Barang Terpilih:
- Barang5
- Barang6
- Barang7
- Barang8
- Barang9
```

### Grafik Perkembangan Fitness

Grafik menunjukkan tiga kurva selama 50 generasi:

| Warna      | Keterangan                                |
| ---------- | ----------------------------------------- |
| 🔵 Biru    | Fitness tertinggi dalam populasi          |
| 🔴 Merah   | Fitness rata-rata populasi                |
| 🟡 Kuning  | Fitness terendah dalam populasi           |
| ⚫ Abu-abu | Nilai fitness tiap individu (titik-titik) |

> **Catatan:** Nilai yang naik-turun secara acak adalah hal yang **normal** dalam GA. Ini mencerminkan sifat variatif GA yang mengeksplorasi berbagai kemungkinan solusi di setiap generasi.

---

## Parameter GA

Berikut adalah parameter yang dapat diubah di `main.py`:

```python
run_ga(
    jumlah_generasi = 50,   # Berapa kali populasi berevolusi
    jumlah_populasi = 20,   # Jumlah individu dalam populasi
    prob_crossover  = 0.5,  # Probabilitas crossover terjadi (0.0 – 1.0)
    prob_mutasi     = 0.1,  # Probabilitas mutasi terjadi (0.0 – 1.0)
    kapasitas_tas   = 50    # Kapasitas maksimum tas (satuan bobot)
)
```

**Panduan tuning parameter:**

| Parameter         | Nilai Kecil                                   | Nilai Besar                              |
| ----------------- | --------------------------------------------- | ---------------------------------------- |
| `jumlah_generasi` | Evolusi singkat, solusi mungkin belum optimal | Lebih optimal, tapi lebih lambat         |
| `jumlah_populasi` | Eksplorasi terbatas                           | Eksplorasi lebih luas, lebih lambat      |
| `prob_crossover`  | Sedikit kombinasi gen                         | Banyak kombinasi, diversitas tinggi      |
| `prob_mutasi`     | Stabil, konvergensi cepat                     | Banyak perubahan acak, risiko divergensi |

---
