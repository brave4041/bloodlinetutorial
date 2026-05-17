# Dokumentasi Konfigurasi Blacklist Database - illenium-appearance

Panduan teknis ini menjelaskan cara mengkonfigurasi sistem blacklist pakaian, aksesoris, rambut, wajah, dan tato menggunakan tabel database `ped_half`. Sistem ini memungkinkan Anda memblokir item tertentu dan memberikan pengecualian (whitelist) berdasarkan Citizen ID, Discord ID, Job, Gang, atau waktu kedaluwarsa tertentu.

---

## 1. Skema Tabel Database (`ped_half`)

Berikut adalah detail kolom pada tabel `ped_half` beserta format pengisiannya:

* **`type`** (VARCHAR): Menentukan kategori item yang ingin diblokir. Format penulisan harus tepat agar sistem mengenalnya (detail ada pada poin 2).
* **`drawables`** (TEXT): Berisi list ID pakaian/drawable yang diblokir dalam format JSON Array. Contoh: `[700]` atau `[100, 101, 102]`.
* **`names`** (TEXT): Digunakan khusus untuk pencocokan nama (seperti nama tato) dalam format JSON Array. Contoh: `["Tattoo_Custom_01"]`.
* **`citizenid`** (VARCHAR): Citizen ID player yang diberi izin untuk memakai item tersebut (pengecualian/whitelist). Mendukung satu ID, daftar terpisah koma, atau JSON Array. Contoh: `QIZ12059, YCZ49844` atau `["QIZ12059", "YCZ49844"]`.
* **`discordid`** (VARCHAR): ID Discord player yang terhubung secara berurutan dengan citizenid. Mendukung format yang sama dengan citizenid. Contoh: `748028551420444693, 328193737857564674`.
* **`jobs`** (TEXT): Pekerjaan yang diizinkan menggunakan item tersebut dalam format JSON Array. Contoh: `["police", "sheriff"]`.
* **`gangs`** (TEXT): Geng yang diizinkan menggunakan item tersebut dalam format JSON Array. Contoh: `["dummy"]`.
* **`expiry`** (DATE): Batas tanggal berlakunya izin (whitelist) bagi player. Format: `YYYY-MM-DD`. Contoh: `2026-05-31`.
* **`disablehead`** (TINYINT): Khusus tipe decals/wajah. Jika diisi `1` (true), player yang memiliki akses ke decals tersebut otomatis diberikan izin untuk mengedit seluruh bentuk wajah (headBlend) tanpa batasan.

*Catatan: Kolom yang tidak digunakan untuk suatu baris cukup dibiarkan bernilai `NULL`.*

---

## 2. Aturan Penulisan Kolom `type`

Kolom `type` menggunakan penulisan berbasis string dengan pola tertentu. Sistem ini bersifat case-insensitive, namun disarankan mengikuti penulisan standar berikut:

### A. Komponen Pakaian (Components)
Format: `{gender}_components_{componentKey}`

* **Ganti `{gender}`** dengan: `male` atau `female`
* **Ganti `{componentKey}`** dengan salah satu key berikut sesuai ID komponen GTA V:
  * `masks` (Masker - ID 1)
  * `upperBody` (Tangan/Lengan - ID 3)
  * `lowerBody` (Celana - ID 4)
  * `bags` (Tas - ID 5)
  * `shoes` (Sepatu - ID 6)
  * `scarfAndChains` (Kalung/Dasi/Scarf - ID 7)
  * `shirts` (Baju Dalam - ID 8)
  * `bodyArmor` (Rompi - ID 9)
  * `decals` (Decals/Logo - ID 10)
  * `jackets` (Baju Luar/Jaket - ID 11)

*Contoh penulisan:* `female_components_scarfAndChains` atau `male_components_decals`.

### B. Aksesoris (Props)
Format: `{gender}_props_{propKey}`

* **Ganti `{gender}`** dengan: `male` or `female`
* **Ganti `{propKey}`** dengan salah satu key aksesoris berikut:
  * `hats` (Topi/Helm - ID 0)
  * `glasses` (Kacamata - ID 1)
  * `ear` (Aksesoris Telinga - ID 2)
  * `watches` (Jam Tangan - ID 6)
  * `bracelets` (Gelang - ID 7)

*Contoh penulisan:* `male_props_hats` atau `female_props_glasses`.

### C. Rambut, Wajah, dan Tato (Hair, HeadBlend, Tattoos)
* **Gaya Rambut:** `male_hair` atau `female_hair`
* **Bentuk Wajah Custom:** `male_headblend` atau `female_headblend`
* **Tato:** `tattoos`

---

## 3. Contoh Kasus Pengisian Data

### Contoh 1: Whitelist Pakaian Khusus Gang (Seragam Gang)
Ingin memblokir kalung ID 700 (Female) untuk semua orang, kecuali bagi anggota gang `dummy`.
* `type`: `female_components_scarfAndChains`
* `drawables`: `[700]`
* `gangs`: `["dummy"]`
* *Kolom lainnya:* `NULL`

### Contoh 2: Whitelist Pakaian Khusus Beberapa Player (Custom Outfit)
Ingin memblokir lencana decals ID 101 (Male) untuk semua orang, kecuali untuk dua player dengan citizen ID `QIZ12059` dan `YCZ49844`. Player tersebut juga diizinkan mengubah custom face (`disablehead = 1`) hingga batas tanggal 31 Mei 2026.
* `type`: `male_components_decals`
* `drawables`: `[101]`
* `citizenid`: `QIZ12059, YCZ49844`
* `discordid`: `748028551420444693, 328193737857564674`
* `disablehead`: `1`
* `expiry`: `2026-05-31`
* *Kolom lainnya:* `NULL`

### Contoh 3: Whitelist Pakaian Dinas Faksi / Pekerjaan (Seragam Job)
Ingin memblokir jaket ID 150 (Male) untuk publik, kecuali untuk mereka yang memiliki job `police` atau `ambulance`.
* `type`: `male_components_jackets`
* `drawables`: `[150]`
* `jobs`: `["police", "ambulance"]`
* *Kolom lainnya:* `NULL`

### Contoh 4: Memblokir Total Item (Global Blacklist)
Ingin melarang total penggunaan gaya rambut ID 12 (Male) untuk seluruh player di server tanpa pengecualian.
* `type`: `male_hair`
* `drawables`: `[12]`
* *Kolom lainnya:* `NULL`

---

## 4. Cara Sinkronisasi Data Baru

Setiap kali ada perubahan data (tambah, edit, atau hapus) pada tabel database `ped_half`:

1. Anda tidak perlu me-restart server atau mematikan resource.
2. Cukup jalankan perintah berikut di konsol server atau langsung di dalam game (khusus akun dengan izin admin):
   ```bash
   /reloadblacklist
   ```
3. Sistem secara otomatis membaca ulang data database terbaru, menyusunnya kembali ke memori, dan menyinkronkan daftar proteksi pakaian ke semua player yang sedang aktif.
