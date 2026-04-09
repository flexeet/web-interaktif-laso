# Charm Bracelet Builder

Web app interaktif untuk custom design charm bracelet — user bisa pilih ukuran, drag & drop charm dari library ke slot bracelet, lihat preview real-time, dan checkout sebagai 1 order custom. Dibangun sebagai single HTML file (no build step).

---

## Demo

Buka `index.html` via local web server (lihat [Cara Menjalankan](#cara-menjalankan)).

## Fitur

- **Bracelet builder** dengan 5 ukuran (Junior 15 link / Small 17 / Medium 19 / Big 21 / Max 23 link). Harga base ikut size: Rp 100.000 – Rp 150.000
- **34 charm** terbagi 2 theme (22 Flower + 12 Halloween). Harga charm Rp 50.000 – Rp 100.000 per item
- **Pointer-based drag & drop**: drag charm dari library ke slot bracelet manapun. Drag preview ngikut cursor smoothly
- **Klik shortcut**: klik charm di library = auto-fill ke slot kosong pertama. Klik charm di bracelet = remove
- **Swap antar slot**: drag charm dari satu slot ke slot lain = tukar posisi
- **Live cart sidebar**: list charm yang dipilih + posisi + harga + tombol hapus
- **Live total kalkulasi**: base bracelet + sum harga charm, format Rupiah Indonesia
- **Filter & search**: tab theme (All / Flower / Halloween) + search bar by nama charm
- **Add to cart**: dump JSON order ke `console.log` (siap di-hook ke API backend)
- **Toast notification** untuk feedback aksi user

## Tech Stack

- **HTML + CSS + Vanilla JavaScript** (no framework, no build step)
- [Remix Icon](https://remixicon.com/) (CDN) — UI icons
- [Google Fonts](https://fonts.google.com/) — Inter & Cormorant Garamond
- Image charm di-host di CDN external (`cdn.flxr2.com`)

Total ~33 KB, single file.

## File Structure

```
bracelet-builder/
├── index.html       # All-in-one: HTML + CSS + JS + data charm
└── README.md
```

## Cara Menjalankan

File ini perlu di-serve via HTTP (bukan double-click `file://`) supaya CDN image, font, dan beberapa fitur drag jalan.

### Pakai Python (paling simpel)

```bash
cd bracelet-builder
python -m http.server 4180
```

Buka [http://localhost:4180](http://localhost:4180)

### Pakai Node.js

```bash
npx serve -l 4180
```

### Pakai VS Code

Install ekstensi "Live Server" → klik kanan `index.html` → "Open with Live Server"

## Arsitektur Kode

Semua logic ada di `index.html` dalam 1 `<script>` block. Pattern utama: **single source of truth via array**.

```js
const state = {
  size: 19,                              // jumlah link bracelet
  slots: new Array(19).fill(null),       // tiap slot = charm object atau null
  activeTheme: 'all',                    // filter library
  search: '',                            // search query
};
```

Semua tampilan (canvas bracelet, cart sidebar, total, count) di-derive dari `state.slots`. Setiap perubahan = mutate array → `renderAll()` rebuild DOM dari nol.

### Komponen Utama

| Bagian | Fungsi |
|---|---|
| `CHARMS` | Array data semua charm (id, nama, theme, harga, image URL) |
| `THEMES` | Daftar tab kategori library |
| `SIZE_LABEL` | Mapping size → nama, panjang cm, harga base |
| `renderBracelet()` | Generate slot bracelet dari `state.slots` |
| `renderCharmGrid()` | Generate grid charm di library, apply filter & search |
| `renderCart()` | Generate sidebar cart + total + breakdown harga |
| `startDrag()` | Mulai pointer-based drag, bikin floating preview element |
| `onPointerMove()` | Update posisi preview + deteksi slot drop target via `elementFromPoint` |
| `onPointerUp()` | Drop charm ke slot, atau fallback ke "click" (add/remove) |

### Custom Drag System

Project ini **tidak pakai HTML5 native drag-and-drop** karena `setDragImage()` flaky (gambar belum keload saat snapshot). Sebagai gantinya: pointer events (`pointerdown` / `pointermove` / `pointerup`) + floating element yang di-track manual via `transform: translate(x, y)`. Ini bikin drag visual selalu visible sepanjang gerakan, smooth, dan konsisten cross-browser.

## Customization

### Tambah / Ganti Charm

Edit `CHARMS` array di `index.html`. Image bisa di-host dimana aja (URL absolute):

```js
const CHARMS = [
  ...buildSet('Charm-Flower',   'flower',    22, 50000, 10000, 'Flower Charm'),
  ...buildSet('Charm-hallowen', 'halloween', 12, 70000, 10000, 'Halloween Charm'),
];
```

`buildSet(prefix, theme, count, basePrice, step, label)`:
- `prefix` — nama file di CDN (`{prefix} (1).png`, `{prefix} (2).png`, ...)
- `theme` — id theme untuk filter
- `count` — jumlah charm di koleksi
- `basePrice` + `step` — harga rotasi `basePrice + ((i % 4) * step)`

### Tambah Theme Baru

Tambah entry di `THEMES` array:

```js
{ id: 'christmas', name: 'Christmas', icon: 'ri-gift-fill' }
```

### Ganti Harga Bracelet

Edit `SIZE_LABEL` di `index.html`:

```js
const SIZE_LABEL = {
  15: { name: 'Junior', cm: 13, price: 100000 },
  17: { name: 'Small',  cm: 15, price: 110000 },
  // ...
};
```

### Ganti Image Bracelet Base

Edit `MAIN_BEAD` constant:

```js
const MAIN_BEAD = CDN + 'Charm%20Main.png';
```

### Connect ke Backend

Cari handler `addCart` di bagian event bindings. Saat ini dump JSON ke console:

```js
console.log('ORDER:', order);
```

Ganti dengan POST ke API kamu:

```js
fetch('/api/orders', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(order),
});
```

Format `order` object:

```json
{
  "type": "Charm Bracelet Classic Medium",
  "size": "17 cm (19 links)",
  "basePrice": 120000,
  "charms": [
    { "position": 1, "name": "Flower Charm 1", "img": "...", "price": 60000 },
    { "position": 5, "name": "Halloween Charm 6", "img": "...", "price": 80000 }
  ],
  "total": 260000,
  "totalFormatted": "Rp 260.000"
}
```

## Deployment

### GitHub Pages

```bash
git init
git add index.html README.md
git commit -m "Initial commit"
git push -u origin main
```

Settings → Pages → Source: `main` branch, root → Save. URL otomatis: `https://<username>.github.io/<repo>/`

### Netlify Drop

Buka [netlify.com/drop](https://app.netlify.com/drop) → drag folder → done.

### Vercel

```bash
npm i -g vercel
vercel
```

## Roadmap (Ide Pengembangan)

- [ ] Save / load design ke `localStorage` atau backend
- [ ] Engraving / text custom di charm
- [ ] Mobile responsive (saat ini desktop-first)
- [ ] Multi-bracelet (user bisa bikin > 1 design dalam 1 sesi)
- [ ] Material filter (rose gold, steel, dll)
- [ ] Wishlist / favorit
- [ ] Share design via URL (state encoded di query string)
- [ ] Integrasi payment gateway (Midtrans, Xendit, dll)

## Lisensi

Free to use & modify. Image charm dari `cdn.flxr2.com` adalah aset milik pemilik repo.
