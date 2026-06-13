# 🎂 Birthday Website — Panduan Deploy

## Cara Pakai

### 1. Edit Nama (Wajib!)
Buka `index.html`, cari baris:
```js
const NAMA = "Sayang";
```
Ganti `"Sayang"` dengan nama dia, misal:
```js
const NAMA = "Rina";
```

### 2. Tambahkan Musik (Opsional tapi sangat direkomendasikan!)
- Siapkan file musik format `.mp3`
- Rename jadi `music.mp3`
- Taruh di folder yang sama dengan `index.html`

Musik gratis yang aesthetic bisa download dari:
- https://pixabay.com/music/search/romantic/
- https://freemusicarchive.org

### 3. Deploy ke GitHub Pages (GRATIS & PERMANEN)

**Langkah-langkah:**

1. Buat akun GitHub di https://github.com (kalau belum punya)

2. Buat repository baru:
   - Klik tombol **+** → **New repository**
   - Nama repo: `birthday-[nama-dia]` (contoh: `birthday-rina`)
   - Set ke **Public**
   - Klik **Create repository**

3. Upload file:
   - Klik **Add file** → **Upload files**
   - Upload `index.html` dan `music.mp3` (kalau ada)
   - Klik **Commit changes**

4. Aktifkan GitHub Pages:
   - Pergi ke tab **Settings** di repo tersebut
   - Scroll ke bagian **Pages** (di sidebar kiri)
   - Di **Source**, pilih **Deploy from a branch**
   - Branch: pilih **main** → folder: **/ (root)**
   - Klik **Save**

5. Tunggu ~1-2 menit, lalu link-nya muncul:
   ```
   https://username-kamu.github.io/birthday-rina/
   ```

Tinggal kirim link itu ke dia! 🎉

---

## Fitur Website
- 💌 Animasi amplop pembuka (tap untuk buka)
- 📸 Slot foto (tap lingkaran untuk upload foto dia)
- 🎵 Musik background dengan tombol play/pause
- 🎊 Animasi confetti & floating hearts
- ⭐ Background bintang berkedip
- 🎂 Kue yang bisa di-tap untuk animasi kejutan
- 📱 Responsive — bisa dibuka di HP
- 🌙 Dark mode friendly

---

## Tips
- Foto terbaik adalah foto berbentuk kotak (1:1) agar pas di lingkaran
- Kalau mau ganti pesan, edit bagian `id="message-text"` di index.html
- Kalau mau ganti nama di wishes, edit bagian `class="wishes-grid"`
