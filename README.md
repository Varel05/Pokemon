# 📘 Dokumentasi Notebook: Pengolahan Data Pokémon + Auto-Generator Tim

## 📝 Deskripsi
Notebook ini digunakan untuk:
1. **Menggabungkan data Pokémon milik pengguna** dengan statistik resmi dari PokémonDB & PokéAPI
2. **Mengklasifikasikan peran (Role)** tiap Pokémon → Sweeper, Tank/Wall, Balanced, Support/Utility
3. Menyimpan hasilnya ke file `pokemon_with_stats_and_roles.xlsx`  
4. Menggunakan file tersebut untuk membangun **3 alternatif komposisi tim Pokémon otomatis**

---

## 📂 Sumber Data

1. **Input User (pokemon.xlsx)**  
   - Berisi daftar Pokémon yang dimiliki user:  
     ```
     DexNo | Name | Gender
     ```
2. **PokémonDB**  
   - Di-scrape untuk mengambil **base stats (HP, Attack, Defense, Speed, dll.)**
3. **PokéAPI**  
   - Digunakan untuk mengambil **Egg Group** setiap Pokémon

---

## ⚙️ Bagian 1: Pengolahan Data Pokémon

Langkah yang dilakukan:

1. **Upload file Excel** `pokemon.xlsx` (berisi DexNo, Name, Gender)
2. **Scrape Base Stats** dari `https://pokemondb.net/pokedex/all`
3. **Ambil Egg Groups** dari `https://pokeapi.co/api/v2/pokemon-species/{dex_no}`
4. Gabungkan semua informasi menjadi satu tabel lengkap:
   - DexNo, Name
   - HP, Attack, Defense, Sp. Atk, Sp. Def, Speed
   - Type1, Type2
   - EggGroup1, EggGroup2

---

## 🔄 Logika Kategori Peran Pokémon

Setelah semua stat lengkap, tiap Pokémon akan diberi **Role** otomatis:

- **Sweeper** → Offense tinggi (Attack ≥ 110 atau Sp.Atk ≥ 110) **dan** Speed ≥ 90  
- **Tank/Wall** → HP ≥ 80 **dan** (Defense ≥ 120 atau Sp.Def ≥ 120)  
- **Balanced** → Total stat ≥ 500 (tidak ekstrem di offense/defense)  
- **Support/Utility** → Sisanya (biasanya Pokémon setup/healing/debuff)  

Contoh:  
- **Gengar** → Sweeper (Sp.Atk + Speed tinggi)  
- **Blissey** → Tank/Wall (HP & Sp.Def besar)  
- **Dragonite** → Balanced (BST tinggi & serbaguna)  
- **Amoonguss** → Support/Utility (stat biasa tapi bisa Spore)

---

## 📤 Output Bagian 1

Setelah selesai, akan dibuat file **`pokemon_with_stats_and_roles.xlsx`**, yang menjadi input untuk tahap berikutnya (**Auto-Generator Tim**).

---

## ⚙️ Bagian 2: Auto-Generator Tim Pokémon

Setelah file tersedia, notebook berikutnya digunakan untuk **membangun rekomendasi tim otomatis**:
1. Load `pokemon_with_stats_and_roles.xlsx`
2. Pilih **Pokémon favorit** (opsional)
3. Sistem akan memilih:
   - 2 Sweeper
   - 2 Tank/Wall
   - 2 Wall  
4. Menghasilkan **3 alternatif tim** berbeda

---

## ▶️ Cara Menjalankan Notebook di Google Colab

1. Buka link Colab  
2. Jalankan sel **Bagian 1** untuk menghasilkan `pokemon_with_stats_and_roles.xlsx`
3. Jalankan sel **Bagian 2** untuk melihat rekomendasi tim
4. (Opsional) Masukkan nama Pokémon favorit untuk menjadikannya pusat tim

---

